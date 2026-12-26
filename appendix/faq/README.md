# 附錄一：常見問題與錯誤速查

更多錯誤排查條目見 [常見錯誤處理](errors.md)。

## 鏡像相關

### 如何批量清理臨時映像檔？

答：可以使用 `docker image prune` 命令，它預設只刪除虛懸鏡像。加上 `-a` 選項會刪除所有未被容器使用的鏡像，執行前應先確認。

### 如何查看鏡像支援的環境變數？

答：`docker run --rm IMAGE env` 可以列出鏡像中已經設定的環境變數。鏡像支援但沒有預設值的變數不會出現在結果中，需要查閱鏡像的說明文件。

### 本地的映像檔都存放在哪裡？

答：在 Linux 上，全新安裝的 Docker Engine 29 及以後版本預設使用 containerd 鏡像儲存。獨立執行的 containerd 預設將鏡像內容和容器快照保存在 `/var/lib/containerd`，卷和 Docker 組態等資料仍保存在 `/var/lib/docker`。沿用經典 `overlay2` 驅動的安裝將鏡像層保存在 Docker 資料目錄下的 `overlay2/`。具體路徑取決於後端和組態，詳見 [Docker 資料目錄](https://docs.docker.com/engine/daemon/#daemon-data-directory)。

### 建構 Docker 鏡像應該遵循哪些原則？

答：每個鏡像用途明確，只包含執行所需的內容。要點包括：

* 在滿足需求的前提下選擇較小的基礎鏡像，例如 `alpine` 或各語言鏡像的 `slim` 版本；
* 用多階段建構把編譯工具留在建構階段，並在同一條 `RUN` 指令中清理安裝包快取等臨時檔案；
* 指定基礎鏡像和主要軟體的版本，不安裝不需要的依賴；
* 優先安裝發行版軟體源提供的函式庫，定期重新建構鏡像以獲得安全更新；
* 只在安裝過程中使用的變數寫在對應的 `RUN` 指令中，不要用 `ENV` 保留到鏡像裡；
* 用 `.dockerignore` 檔案排除與建構無關的文件。

更多內容請查看 [Dockerfile 最佳做法](../best_practices.md)。

### 碰到網路問題，無法 pull 鏡像，命令列指定 http\_proxy 無效？

答：鏡像由 Docker 守護行程拉取，在命令列中執行 `export http_proxy=...` 只影響客戶端。應在 `daemon.json` 的 `proxies` 欄位中[組態守護行程的代理](https://docs.docker.com/engine/daemon/proxy/)，或在 systemd drop-in 文件中設定 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NO_PROXY` 環境變數，然後重啟 Docker 服務。

建構過程和容器內應用的代理需要另外設定：可以在 `~/.docker/config.json` 的 `proxies` 欄位中統一組態，也可以分別用 `--build-arg` 和 `docker run --env` 指定。

## 容器相關

### 容器退出後，通過 docker container ls 命令查看不到，資料會丟失麼？

答：不會。退出的容器處於終止（exited）狀態，可以通過 `docker container ls -a` 查看，也可以通過 `docker start` 重新啟動。刪除容器時，其可寫層中的資料會一併刪除，命名卷中的資料仍會保留。

### 如何停止所有正在執行的容器？

答：可以使用 `docker stop $(docker container ls -q)` 命令。

### 如何批量清理已經停止的容器？

答：可以使用 `docker container prune` 命令。

### 如何獲取某個容器的 PID 資訊？

答：可以使用以下命令獲取容器主行程在宿主機上的 PID：

```bash
$ docker inspect --format '{{.State.Pid}}' <CONTAINER ID or NAME>
```

### 如何獲取某個容器的 IP 地址？

答：可以使用以下命令。容器連線多個網路時，會逐行輸出各網路中的地址。

```bash
$ docker inspect --format '{{range .NetworkSettings.Networks}}{{println .IPAddress}}{{end}}' <CONTAINER ID or NAME>
```

舊教學課程中的 `{{ .NetworkSettings.IPAddress }}` 在 Docker Engine 29 中會報錯，因為該欄位已經移除。

### 如何給容器指定一個固定 IP 地址，而不是每次重啟容器 IP 地址都會變？

答：建立自訂網路並指定子網，然後在啟動容器時用 `--ip` 指定地址：

```bash
$ docker network create -d bridge --subnet 172.25.0.0/16 my-net

$ docker run --network=my-net --ip=172.25.3.3 -itd --name=my-container busybox:1.38
```

同一自訂網路中的容器可以直接用容器名互相訪問，通常不需要固定 IP。使用 Docker Desktop 時，宿主機無法直接訪問 Linux 容器的 IP，應使用連接埠對應。

### 如何臨時退出一個正在交互的容器的終端，而不終止它？

答：對於使用 `-it` 選項啟動的容器，依次按 `Ctrl-p` 和 `Ctrl-q`。按 `Ctrl-c` 通常會終止容器內的主行程，容器也隨之停止。

### `docker port` 提示 `no public port '80' published for xxx`，該如何處理？

答：`docker port` 只能查看連接埠對應，不能建立對應。出現這個提示，說明建立容器時沒有發布該連接埠，需要重新建立容器：

* 用 `-p HOST_PORT:CONTAINER_PORT` 指定對應關係，例如 `docker run -d -p 8080:80 nginx:1.30-alpine`；
* 或者用 `-P` 將鏡像中 `EXPOSE` 宣告的連接埠全部發布到隨機的宿主機連接埠，再通過 `docker port` 查看實際連接埠。

`Dockerfile` 中的 `EXPOSE` 只是鏡像中繼資料，不會自動發布連接埠。

### 可以在一個容器中同時執行多個應用行程麼？

答：可以，但一般建議每個容器只執行一個服務，便於單獨升級、擴容和查看記錄。確實需要在一個容器中執行多個服務時，可以用 `supervisord` 等行程管理工具，具體做法見 [Docker 官方說明](https://docs.docker.com/engine/containers/multi-service_container/)。

### 如何控制容器佔用 CPU、記憶體等系統資源的份額？

答：在 `docker run` 或 `docker create` 命令中使用以下選項：

* `--cpus`：可用 CPU 數量的上限，例如 `--cpus 1.5`；
* `-c, --cpu-shares`：CPU 權重，只在 CPU 資源緊張時影響分配比例；
* `-m, --memory`：記憶體用量的上限，例如 `-m 512m`；
* `--pids-limit`：行程數的上限。

對於已經建立的容器，可以用 `docker update` 修改這些限制。

## 倉庫相關

### Registry、倉庫和標記有何關係？

答：Registry（註冊伺服器）是儲存和分發鏡像的服務，例如 Docker Hub。一個 Registry 中有多個倉庫（Repository），每個倉庫存放同一軟體的一組鏡像，用標記（Tag）區分版本。例如，`docker.io/library/nginx:1.30-alpine` 中，`docker.io` 是 Registry，`library/nginx` 是倉庫，`1.30-alpine` 是標記。詳見[倉庫](../../02_basic_concept/2.3_repository.md)一節。

## 組態相關

### Docker 的組態檔放在哪裡，如何修改組態？

答：在 Linux 上，守護行程的組態檔是 `/etc/docker/daemon.json`；rootless 模式下是 `~/.config/docker/daemon.json`。檔案不存在時可以自行建立。修改後執行 `sudo systemctl restart docker` 使組態生效，rootless 模式執行 `systemctl --user restart docker`。

使用 Docker Desktop 時，在設定的 Docker Engine 頁面中修改。各選項的含義見 [dockerd](../command/dockerd.md)。

### 如何更改 Docker 的預設儲存位置？

答：在 Linux 上，執行 `docker info --format '{{.DockerRootDir}}'` 可查看 Docker 的資料目錄。可通過 `/etc/docker/daemon.json` 的 `data-root` 指定新位置。使用獨立執行的 containerd 儲存鏡像時，還需單獨設定 containerd 的 `root`。修改路徑不會搬遷已有資料，修改前應先備份。詳見 [Docker 資料目錄組態](https://docs.docker.com/engine/daemon/#configure-the-data-directory-location)。

### 使用記憶體和 swap 限制啟動容器時，出現內核不支援的警告，該如何處理？

答：警告內容為 `Your kernel does not support swap limit capabilities or the cgroup is not mounted. Memory limited without swap.`，表示內核沒有啟用 swap 用量統計，此時只有記憶體限制生效。Linux 6.1 及以後版本的內核始終啟用該統計，不會出現此問題。使用舊內核的 Ubuntu 或 Debian 可以這樣開啟：

* 編輯 `/etc/default/grub` 文件，設定 `GRUB_CMDLINE_LINUX="cgroup_enable=memory swapaccount=1"`；
* 執行 `sudo update-grub`；
* 重啟系統。

根據 [Docker 文件](https://docs.docker.com/engine/daemon/troubleshoot/#kernel-cgroup-swap-limit-capabilities)，啟用統計會佔用約 1% 的記憶體，並使系統整體效能下降約 10%。如果不需要限制 swap，可以忽略該警告。

## Docker 與虛擬化

### Docker 與 LXC 有何不同？

答：兩者都使用 Linux 的命名空間和 cgroups 實作隔離。Docker 早期通過 LXC 執行容器，後來改用自己的 libcontainer，不再依賴 LXC。兩者的主要區別是：

* 用途：LXC 容器通常執行包含 init 的完整系統環境，使用方式接近虛擬機器；Docker 容器通常只執行一個應用；
* 鏡像：Docker 鏡像分層儲存，多個鏡像可以共用相同的層，並可用 Dockerfile 重複建構；
* 分發：Docker 鏡像通過標記和摘要標識版本，可以推送到 Registry，再在其他主機上拉取執行；
* 生態：Docker 鏡像遵循 OCI 規範，可以直接用於 Kubernetes、CI 等系統。

### Docker 與 Vagrant 有何不同？

答：Docker 將應用及其依賴封裝為鏡像，並在容器中執行。Vagrant 用組態檔描述開發機器，可以通過虛擬機器提供程式建立整套客戶作業系統。

### 開發環境中 Docker 和 Vagrant 該如何選擇？

答：若要讓團隊複用同一套應用服務，可用 Docker Compose 描述服務，並在 macOS 或 Windows 上用 [Docker Desktop](https://docs.docker.com/desktop/) 執行 Linux 容器。若需要測試特定內核、系統啟動過程或整台虛擬機器的組態，可用 Vagrant 管理相應的虛擬機器。

## 其他

### Docker 能在非 Linux 平台上執行麼？比如 Windows 或 macOS

答：可以。Docker Desktop 在 Windows 和 macOS 上通過輕量級虛擬機器執行 Linux 容器，安裝方法見[安裝 Docker](../../03_install/README.md)。

### 如何將一台宿主機的 Docker 環境遷移到另一台宿主機？

答：在新主機上用原部署組態重新建立服務，重新拉取鏡像，並備份、恢復資料卷和繫結掛載中的應用資料。對執行中的資料庫，先製作一致性備份。僅複製 `/var/lib/docker` 會遺漏繫結掛載和獨立 containerd 資料目錄中的內容。

### 如何進入 Docker 容器的網路命名空間？

答：在執行 Docker Engine 的 Linux 主機上，可以通過容器主行程的 PID 找到其網路命名空間。下例為它註冊一個臨時名稱，查看網路介面後移除名稱。先將 `container_id` 設為執行中容器的名稱或 ID。

```bash
$ pid=$(docker inspect --format='{{.State.Pid}}' "$container_id")
$ sudo ip netns attach "docker-$pid" "$pid"
$ sudo ip netns exec "docker-$pid" ip address show
$ sudo ip netns delete "docker-$pid"
```

### 如何獲取容器綁定到本地哪個 veth 介面上？

答：連線到網橋的容器通過一對 veth 介面與宿主機相連，宿主機一側的介面名與容器名無關，但可以透過介面索引號找到。容器內的 `/sys/class/net/eth0/iflink` 文件記錄了對端介面的索引號：

```bash
$ docker exec <CONTAINER ID or NAME> cat /sys/class/net/eth0/iflink
206
```

然後在執行 Docker Engine 的 Linux 主機上查找該索引號對應的介面：

```bash
$ ip -o link | grep '^206:'
```

兩端介面的索引號不一定相鄰，不能用容器內介面的索引號加 1 來推算。
