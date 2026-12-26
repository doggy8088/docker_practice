## 伺服器端命令 - dockerd

### 使用說明

`dockerd` 的選項會隨版本變化，應以目標機器上 `dockerd --help` 的輸出為準。

長期生效的設定建議寫入組態檔 `daemon.json`。同一選項不能同時出現在命令列和組態檔中，否則守護行程無法啟動。修改後可以先執行 `dockerd --validate --config-file=/etc/docker/daemon.json` 檢查組態，再重啟守護行程。

### 常用選項：Docker Engine 29.x

* `--config-file="/etc/docker/daemon.json"`：指定守護行程的組態檔路徑；
* `--validate`：檢查組態檔後退出，不啟動守護行程；
* `--data-root=""`：Docker 資料目錄，預設為 `/var/lib/docker`；使用 containerd 鏡像儲存時，鏡像和容器快照預設保存在 `/var/lib/containerd`，不受此選項影響；
* `-H, --host=[]`：指定守護行程的監聽地址（Unix 套接字或 TCP）；
* `-D, --debug`：啟用除錯模式；
* `-l, --log-level="debug|info|warn|error|fatal"`：記錄級別，預設為 `info`；
* `-G, --group=""`：Unix 套接字所屬的使用者組，預設為 `docker`；
* `--containerd=""`：指定 containerd 的 gRPC 地址；
* `--exec-opt=[]`：執行時期執行選項（如 cgroup 驅動）；
* `--default-ulimit=[]`：設定容器預設的 ulimit；
* `--dns=[]` / `--dns-search=[]` / `--dns-opt=[]`：容器的 DNS 組態；
* `--registry-mirror=[]`：Docker Hub 的鏡像加速地址；
* `--insecure-registry=[]`：允許以 HTTP 或不受信任的證書訪問指定的 Registry；
* `--firewall-backend=""`：防火牆後端，可選 `iptables` 或 `nftables`（後者為實驗特性）；
* `--iptables=true|false` / `--ip-forward=true|false` / `--ip-masq=true|false`：是否由 Docker 管理防火牆規則、啟用 IP 轉發、為預設網橋啟用地址偽裝，預設均為是；
* `--ipv6=true|false`：是否為預設網橋啟用 IPv6，預設為否；自訂網路使用 `docker network create --ipv6`；
* `-s, --storage-driver=""` / `--storage-opt=[]`：儲存驅動及參數；
* `--log-driver=""` / `--log-opt=[]`：容器記錄驅動與參數，驅動預設為 `json-file`；
* `--authorization-plugin=[]`：鑑權外掛；
* `--selinux-enabled=true|false`：啟用 SELinux 整合（依賴發行版策略）；
* `--userns-remap=...`：使用者命名空間對應；
* `--tls` / `--tlscacert` / `--tlscert` / `--tlskey` / `--tlsverify`：TLS 組態，守護行程監聽 TCP 地址時應啟用 `--tlsverify`。

### 已移除的選項

舊教學課程中的以下選項已經移除，在 29.x 中使用會導致守護行程無法啟動：

* `-g, --graph`：23.0 版移除，改用 `--data-root`；
* `--cluster-store` / `--cluster-advertise` / `--cluster-store-opt`：23.0 版移除；
* `--disable-legacy-registry`：19.03 版移除。

### 參考

* [官方文件](https://docs.docker.com/reference/cli/dockerd/)
