## 客戶端命令 - docker

### 客戶端命令選項

* `--config=""`：指定客戶端組態檔所在的目錄，預設為 `~/.docker`；
* `-D, --debug=true|false`：是否啟用除錯模式，預設不啟用；
* `-H, --host=[]`：指定要連線的 Docker 守護行程地址，可以為 Unix 套接字 `unix:///path/to/socket`、TCP 地址 `tcp://host[:port]`、SSH 地址 `ssh://[user@]host[:port]` 或 Windows 命名管道 `npipe:////./pipe/docker_engine`，在 Linux 和 macOS 上預設為 `unix:///var/run/docker.sock`；
* `-c, --context=""`：指定連線守護行程時使用的上下文名稱，優先於 `DOCKER_HOST` 環境變數和 `docker context use` 設定的預設上下文；
* `-l, --log-level="debug|info|warn|error|fatal"`：指定記錄輸出級別，預設為 `info`；
* `--tls=true|false`：是否使用 TLS 連線 Docker 守護行程，預設為否，啟用 `--tlsverify` 時自動開啟；
* `--tlscacert=~/.docker/ca.pem`：CA 證書檔案路徑，只信任由該 CA 簽發的證書；
* `--tlscert=~/.docker/cert.pem`：客戶端 TLS 證書檔案路徑；
* `--tlskey=~/.docker/key.pem`：客戶端 TLS 密鑰檔案路徑；
* `--tlsverify=true|false`：是否使用 TLS 並校驗守護行程的證書，預設為否；
* `-v, --version`：輸出客戶端版本後退出。

### 客戶端命令

可以通過 `docker COMMAND --help` 來查看這些命令的具體用法。

* `attach`：將本地的標準輸入、輸出和錯誤流連線到一個正在執行的容器；
* `bake`：按照 HCL、JSON 或 Compose 文件的定義，一次建構一個或多個目標，等同於 `docker buildx bake`；
* `build`：從一個 Dockerfile 建立一個鏡像；
* `builder`：管理建構，包括清理建構快取等；
* `buildx`：擴充建構能力（BuildKit），支援多平台建構、建構快取匯入匯出等（CLI 外掛，詳見第 10 章）；
* `checkpoint`：管理容器檢查點，用於保存和恢復容器執行狀態（實驗特性）；
* `commit`：從一個容器的修改中建立一個新的鏡像；
* `compose`：定義並執行多容器應用（CLI 外掛，詳見第 11 章）；
* `config`：管理 swarm 叢集中的組態項，包括建立、查看、刪除等；
* `container`：管理容器，`run`、`ps`、`exec` 等均是其子命令的快捷形式；
* `context`：管理連線上下文，在多個 Docker 守護行程之間切換；
* `cp`：在容器和本地宿主系統之間複製檔案；
* `create`：建立一個新容器，但並不執行它；
* `diff`：查看容器檔案系統的變化，包括增加、修改和刪除的文件；
* `events`：從伺服器端獲取實時的事件；
* `exec`：在執行的容器內執行命令；
* `export`：將容器的檔案系統匯出為一個 `tar` 包，不包含掛載的資料卷；
* `history`：顯示一個鏡像的歷史資訊；
* `image`：管理鏡像，`images`、`pull`、`build` 等均是其子命令的快捷形式；
* `images`：列出存在的鏡像；
* `import`：匯入一個 `tar` 包來建立鏡像，來源可以是本地檔案、URL 或標準輸入；
* `info`：顯示一些相關的系統資訊；
* `init`：為項目生成 Dockerfile、compose.yaml 等初始文件（CLI 外掛）；
* `inspect`：顯示容器、鏡像、網路、資料卷等物件的詳細資訊；
* `kill`：強制終止一個或多個執行中的容器，預設發送 `SIGKILL` 信號；
* `load`：從一個 tar 包中載入鏡像；
* `login`：登錄到一個 Registry；
* `logout`：從一個 Registry 登出；
* `logs`：獲取容器的記錄；
* `manifest`：管理鏡像的 manifest 與 manifest list，用於發布多架構鏡像；
* `network`：管理 Docker 的網路，包括查看、建立、刪除，以及連線、斷開容器等；
* `node`：管理 swarm 叢集中的節點，包括查看、更新、刪除節點，以及將節點提升為管理節點或降級等；
* `pause`：暫停一個容器中的所有行程；
* `plugin`：管理 Docker 外掛，包括安裝、啟用、禁用、刪除等；
* `port`：查看容器的連接埠對應；
* `ps`：列出容器，預設只列出執行中的容器；
* `pull`：從 Registry 拉取鏡像；
* `push`：將鏡像推送到 Registry；
* `rename`：重新命名一個容器；
* `restart`：重啟一個或多個容器；
* `rm`：刪除給定的若干個容器；
* `rmi`：刪除給定的若干個鏡像；
* `run`：建立一個新容器，並在其中執行給定命令；
* `save`：將一個或多個鏡像保存為 tar 包；
* `scout`：分析鏡像的軟體成分與已知漏洞（CLI 外掛）；
* `search`：在 Docker Hub 中搜尋鏡像；
* `secret`：管理 swarm 叢集中的密鑰，包括建立、查看、刪除等；
* `service`：管理 swarm 叢集中的服務，包括建立、更新、刪除等；
* `stack`：管理 swarm 叢集中的應用棧，包括部署、查看、刪除等；
* `start`：啟動一個或多個已停止的容器；
* `stats`：輸出（一個或多個）容器的資源使用統計資訊；
* `stop`：停止一個或多個執行中的容器，先發送停止信號，超時後強制終止；
* `swarm`：管理 Docker swarm 叢集，包括建立、加入、退出、更新等；
* `system`：查看磁盤佔用、清理無用資料、獲取系統資訊和事件等；
* `tag`：為一個鏡像打標記；
* `top`：查看一個容器中正在執行的行程；
* `unpause`：將一個容器內所有的行程從暫停狀態中恢復；
* `update`：更新一個或多個容器的資源限制和重啟策略；
* `version`：輸出 Docker 的版本資訊；
* `volume`：管理資料卷，包括查看、建立、刪除等；
* `wait`：阻塞直到一個或多個容器停止，然後輸出它們的退出碼。

`config`、`node`、`secret`、`service` 和 `stack` 只在當前節點是 swarm 叢集的管理節點時，才會出現在 `docker --help` 的命令列表中。

### 一張圖總結 Docker 的命令

圖 A-1 展示常用命令如何生成和傳送鏡像、改變容器狀態。

![build、pull、load 得到鏡像，create 和 run 由鏡像建立容器，start、stop、kill、pause、unpause 改變容器狀態，rm 刪除容器](../_images/cmd_logic.svg)

圖 A-1：Docker 命令與鏡像、容器狀態和 Registry 的關係

圖中沒有列出的常用命令，按操作物件歸類如下：

| 操作物件 | 命令 |
|------|------|
| 容器 | `ps`、`logs`、`exec`、`attach`、`cp`、`diff`、`inspect`、`port`、`stats`、`top`、`rename`、`update`、`wait` |
| 鏡像 | `images`、`history`、`inspect`、`tag`、`rmi` |
| 建構 | `buildx`、`bake`、`builder` |
| 網路和資料卷 | `network`、`volume` |
| 多容器應用 | `compose` |
| 守護行程 | `info`、`version`、`events`、`system` |
| Swarm 叢集 | `swarm`、`node`、`service`、`stack`、`secret`、`config` |

### 參考

* [官方文件](https://docs.docker.com/reference/cli/docker/)
