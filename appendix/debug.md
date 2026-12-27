## 附錄五：如何除錯 Docker

### 開啟 Debug 模式

在 Linux 上，將以下內容寫入守護行程的組態檔 `/etc/docker/daemon.json`。文件已有其他組態時，只新增 `debug` 一項。

```json
{
  "debug": true
}
```
向守護行程發送 `SIGHUP` 信號，使其重新載入組態，無須重啟。

```bash
$ sudo kill -SIGHUP $(pidof dockerd)
```
此後 dockerd 會輸出更詳細的記錄。使用 systemd 的發行版可以這樣查看：

```bash
$ sudo journalctl -u docker.service -f
```
Docker Desktop 使用者應在設定的 Docker Engine 頁面中修改組態。

### 檢查內核記錄

容器行程因記憶體不足被終止，或網橋、儲存驅動出現例外時，內核記錄中通常有相應記錄。

```bash
$ sudo dmesg -T | grep -i 'out of memory'
$ sudo dmesg -T | grep -i -E 'docker|veth|overlay'
```

### Docker 不回應時處理

向 dockerd 發送 `SIGUSR1` 信號，它會把所有 goroutine 的堆棧寫入檔案，並在記錄中給出檔案路徑。該信號不會終止守護行程。

```bash
$ sudo kill -SIGUSR1 $(pidof dockerd)
$ sudo journalctl -u docker.service | grep -i 'goroutine stacks'
```

### 重置 Docker 本地資料

如果只是需要釋放空間，應優先使用以下命令。它會刪除已停止的容器、未使用的網路、虛懸鏡像和未使用的建構快取，預設不刪除資料卷。

```bash
$ docker system prune
```
Docker Desktop 使用者可以在 Troubleshoot 頁面中恢復出廠設定。

在 Linux 上，先查看 Docker 的資料目錄（`Docker Root Dir`）、`Live Restore Enabled` 和執行中的容器。

```bash
$ docker info
$ docker ps
```

Docker 和 containerd 可以分別組態[資料目錄](https://docs.docker.com/engine/daemon/#daemon-data-directory)。啟用 [live restore](https://docs.docker.com/engine/daemon/live-restore/) 後，即使 Docker 已停止，容器也可能還在執行。目錄不明、啟用了 live restore，或 Kubernetes 等程式共用 containerd 時，到此為止。不要停止 containerd，也不要刪除這兩個目錄。

在獨佔且空閒的實驗虛擬機器上，如需徹底重置，先將[資料卷備份](../08_data/8.1_volume.md)和組態檔保存到機外。在新虛擬機器上恢復，核對應用資料。備份、恢復和核對都成功後，才可回收舊虛擬機器。

### 常見故障排查

#### 容器啟動失敗

如果容器啟動後立即退出，先用 `docker logs <容器>` 查看輸出，再根據 `docker ps -a` 顯示的退出碼判斷原因。

* **退出碼 1**：應用程式報錯退出，常見原因是組態錯誤或依賴缺失。
* **退出碼 126**：命令存在但無法執行，通常是文件缺少執行權限。
* **退出碼 127**：找不到命令，應檢查 `ENTRYPOINT` 和 `CMD` 指定的程式是否存在。
* **退出碼 137**：主行程被 `SIGKILL` 終止，可能是記憶體不足，也可能是執行了 `docker kill` 或停止超時。執行以下命令，輸出 `true` 說明發生過記憶體不足，應檢查應用的記憶體用量，並調整 `--memory` 限制。

  ```bash
  $ docker inspect --format '{{.State.OOMKilled}}' <容器>
  ```

#### 網路連線問題

##### 容器內部無法聯網

1. 在容器內用 `ping 8.8.8.8` 測試連通性，用 `nslookup docker.com` 測試域名解析。精簡鏡像可能沒有這些工具。
2. 只有域名解析失敗時，檢查 `/etc/docker/daemon.json` 中的 DNS 組態。
3. 兩項都失敗時，檢查宿主機防火牆（iptables、nftables 或 firewalld）是否攔截了轉發。

##### 連接埠對應不通

1. 用 `docker port <容器>` 確認對應關係，用 `sudo ss -tnlp` 確認宿主機連接埠正在監聽。
2. 確認應用在容器內監聽 `0.0.0.0`，而不是 `127.0.0.1`。監聽 `127.0.0.1` 時，只有同一網路命名空間內的行程才能訪問，連接埠對應不會生效。

#### 鏡像拉取失敗

* **connection refused**：檢查網路和代理設定。
* **not found**：檢查鏡像名稱和標記的拼寫。
* **EOF 或 timeout**：網路不穩定，可以重試或組態[鏡像加速器](../03_install/3.9_mirror.md)。
