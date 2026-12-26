## 附錄七：術語表

本附錄解釋書中常見的術語。

## A

* **Alpine**：一個輕量級的 Linux 發行版，常作為基礎鏡像用於建構體積較小的 Docker 鏡像。
* **API (Application Programming Interface)**：應用程式程式設計介面。Docker 守護行程提供 RESTful API，供客戶端和其他程式呼叫。

## B

* **Base Image（基礎鏡像）**：Dockerfile 中 `FROM` 指令引用的鏡像，新鏡像在它之上建構。常用的有作業系統鏡像（如 `ubuntu`、`alpine`）和語言執行時期鏡像（如 `python`、`node`）。
* **BuildKit**：Docker 的鏡像建構引擎，支援並行建構、快取匯入匯出和建構時掛載。自 Docker 23.0 起，它是建構 Linux 鏡像的預設引擎。
* **Buildx**：Docker CLI 的建構外掛，通過 BuildKit 提供多平台鏡像建構等功能。

## C

* **Cgroups (Control Groups)**：控制組，Linux 內核特性，用於限制和統計一組行程使用的資源（如 CPU、記憶體、磁盤 I/O 和行程數）。
* **Cluster（叢集）**：一組協同工作的節點（如主機、虛擬機器等），在容器領域常指 Kubernetes 叢集。
* **Compose (Docker Compose)**：用於定義和執行多容器應用的工具，在 YAML 檔案中描述應用的服務、網路和資料卷。
* **Container（容器）**：鏡像的執行實例，在鏡像的唯讀層之上增加一個可寫層，並與其他容器和宿主機隔離。
* **containerd**：CNCF 畢業的容器執行時期，負責鏡像的傳輸與儲存，並管理容器的生命週期。Docker 和 Kubernetes 都可以使用它。

## D

* **Daemon（守護行程）**：Docker 的後台行程 `dockerd`，負責處理 Docker API 請求，管理鏡像、容器、網路和資料卷等物件。
* **Docker**：開源的容器平台，將應用及其依賴封裝為鏡像，並以容器的形式執行。
* **Docker Desktop**：整合了 Docker Engine、Docker CLI、Docker Compose 和 Kubernetes 等元件的桌面應用，適用於 macOS、Windows 和 Linux。
* **Docker Hub**：Docker 公司運營的公共 Registry，也是 Docker 預設使用的 Registry。
* **Dockerfile**：描述鏡像建構步驟的文字檔案，Docker 按照其中的指令建構鏡像。

## E

* **etcd**：強一致的分佈式鍵值儲存，Kubernetes 用它保存叢集狀態。

## I

* **Image（鏡像）**：用於建立容器的唯讀範本，包含應用所需的檔案系統和執行組態。

## K

* **Kubernetes (K8s)**：開源的容器編排引擎，用於自動化容器化應用程式的部署、擴充和管理。

## L

* **Layer（鏡像層）**：鏡像由多個唯讀層組成，Dockerfile 中的 `RUN`、`COPY` 和 `ADD` 指令會產生新的檔案系統層。各層通過聯合檔案系統疊加，形成完整的檔案系統。

## M

* **Multistage Build（多階段建構）**：在一個 Dockerfile 中使用多個 `FROM` 指令，只把所需的建構產物從前面的階段複製到最終階段，以減小鏡像體積。

## N

* **Namespace（命名空間）**：Linux 內核特性，用於隔離行程、網路、掛載點等系統資源，使容器內的行程只能看到自己的一份。
* **Node（節點）**：容器叢集（如 Kubernetes）中的一台工作機器，可以是物理機或虛擬機器。

## O

* **OCI (Open Container Initiative)**：開放容器倡議，Linux 基金會下的項目，制定容器執行時期、鏡像格式和鏡像分發三項規範。
* **Orchestration（編排）**：自動完成容器的部署、排程、擴縮容和網路組態，常用工具有 Kubernetes 和 Docker Swarm。

## P

* **Pod**：Kubernetes 中可部署的最小計算單元，包含一個或多個緊密相關的容器，這些容器共享網路命名空間，並可以共享儲存卷。
* **Prometheus**：開源的監控和告警系統，CNCF 畢業項目，常用於監控容器和 Kubernetes 叢集。

## R

* **Registry（註冊伺服器）**：儲存和分發鏡像的服務，例如 Docker Hub。
* **Repository（倉庫）**：同一軟體的鏡像集合，用標記區分版本，例如 `nginx`。一個 Registry 中可以有多個 Repository。

## S

* **Swarm (Docker Swarm)**：Docker Engine 內建的叢集管理和編排功能，將多台 Docker 主機組成一個叢集。維護節點時通常將節點可用性設為 `Drain`，這只影響 Swarm 服務的排程，不會停止該節點上獨立執行的容器。

## U

* **UFS (Union File System)**：聯合檔案系統，將多個目錄疊加為一個統一的檢視，寫入的內容只保存在最上層。Docker 在 Linux 上通常使用 OverlayFS。

## V

* **Volume（資料卷）**：由 Docker 管理的儲存，掛載到容器內的目錄，不經過聯合檔案系統。用於持久儲存資料，或在多個容器之間共享檔案。
