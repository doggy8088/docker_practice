## 附錄八：Docker 學習路線圖與知識體系

本附錄給出學習 Docker 的分階段路線、知識點依賴關係、認證考試說明和常見面試題。

### 學習階段劃分

學習 Docker 可以分為四個階段。文中的時間是粗略估計，可按自己的基礎和每週可用的時間調整。

#### 第一階段：基礎入門（第 1～2 周）

**學習目標：**

- 理解容器化的基本概念
- 能夠執行、管理基本的容器
- 瞭解鏡像和倉庫的基本操作

**核心內容：**
```text
Docker 簡介
├── 為什麼需要 Docker
├── 容器與虛擬機器的區別
└── Docker 的三大核心概念
    ├── 鏡像（Image）
    ├── 容器（Container）
    └── 倉庫（Repository）

基礎命令
├── docker run / create / start / stop / rm
├── docker ps / logs / exec / inspect
├── docker pull / push / tag
└── docker build -t

Docker 安裝組態
├── Linux 平台安裝
├── macOS 和 Windows 安裝
├── 鏡像加速器組態
└── 權限和使用者組態
```
**學習資源：**

- [Docker 官方學習路徑](https://docs.docker.com/learn/)
- 本書入門篇的第 1～3 章：Docker 簡介、基本概念與安裝
- [Docker CLI 參考](https://docs.docker.com/reference/cli/docker/)

**時間投入：**

- 理論學習：3～4 小時
- 實操練習：8～10 小時

**驗證學習成果：**

完成以下任務，說明已經掌握基礎操作：

1. 執行 Nginx 官方鏡像，將連接埠對應到 8080，訪問 `http://localhost:8080`；
2. 用 `docker exec` 進入容器，修改首頁內容；
3. 編寫 Dockerfile，將修改後的首頁封裝為新鏡像；
4. 將鏡像推送到 Docker Hub（需要註冊帳戶）。

#### 第二階段：核心開發（第 3～6 周）

**學習目標：**

- 掌握 Dockerfile 編寫
- 能夠建構自己的應用鏡像
- 理解資料管理和網路組態
- 熟悉 Docker Compose 編排

**核心內容：**
```text
Dockerfile 指令詳解
├── FROM / RUN / COPY / ADD
├── WORKDIR / ENV / ARG
├── EXPOSE / CMD / ENTRYPOINT
├── VOLUME / USER / HEALTHCHECK
└── 最佳做法和效能最佳化
    ├── 分層快取機制
    ├── 減少鏡像體積
    ├── 多階段建構
    └── 安全最佳做法

容器資料管理
├── 資料卷（Volume）
│   ├── 命名卷
│   ├── 匿名卷
│   └── 卷掛載最佳做法
├── 繫結掛載（Bind Mount）
│   ├── 宿主機路徑對應
│   └── 權限和隔離
└── tmpfs 掛載
    └── 臨時檔案系統

容器網路
├── 網路型別
│   ├── bridge（預設）
│   ├── host
│   ├── overlay
│   └── macvlan / ipvlan
├── 連接埠對應
├── 容器間通信
├── DNS 組態
└── 自訂網路

Docker Compose
├── compose.yaml 編寫
├── services 定義
├── volumes 組態
├── networks 組態
├── 依賴關係
├── 環境變數
└── 命令操作
    ├── up / down / ps / logs
    ├── exec / run
    └── build / push
```
**學習資源：**

- 本書入門篇的第 4～6 章（鏡像、容器、倉庫）和進階篇的第 7～11 章
- [Docker 官方最佳做法](https://docs.docker.com/build/building/best-practices/)
- [Dockerfile 參考](https://docs.docker.com/reference/dockerfile/)

**時間投入：**

- 理論學習：8～10 小時
- 實操練習：30～40 小時

**專案實戰：**
```text
項目 1: Python Web 應用（Flask/Django）
- 編寫多階段 Dockerfile
- 使用 Compose 組態資料庫
- 實作熱多載開發環境

項目 2: Node.js 微服務
- 最佳化鏡像大小
- 組態 Compose 多個服務
- 設定網路和環境變數

項目 3: 資料庫容器化
- PostgreSQL/MySQL 組態
- 資料持久化
- 備份恢復策略
```

#### 第三階段：生產最佳化（第 7～12 周）

**學習目標：**

- 掌握容器安全最佳做法
- 理解效能監控和最佳化
- 學會容器編排（Kubernetes 基礎）
- 熟悉 CI/CD 整合

**核心內容：**
```text
容器安全
├── 鏡像安全
│   ├── 漏洞掃描（Trivy/Grype/Snyk）
│   ├── 鏡像簽名和驗證（Cosign）
│   ├── SBOM 生成和管理
│   └── 供應鏈安全
├── 執行時期安全
│   ├── 使用者和權限
│   ├── Linux 能力機制
│   ├── AppArmor 和 SELinux
│   ├── Rootless 容器
│   └── 安全的 Docker socket 訪問
└── 宿主機安全
    ├── API 訪問控制
    ├── TLS 認證
    └── 審計記錄

效能監控和最佳化
├── 監控指標體系
│   ├── CPU / 記憶體 / 網路 / I/O
│   └── 應用級指標
├── 監控工具
│   ├── docker stats
│   ├── cAdvisor
│   ├── Prometheus
│   └── Grafana
├── 效能最佳化
│   ├── 鏡像大小最佳化
│   ├── 記憶體和 CPU 限制
│   ├── OOM 診斷和處理
│   └── 網路效能最佳化
└── 記錄管理
    ├── 記錄驅動組態
    ├── ELK Stack
    └── 記錄聚合

容器編排基礎
├── Kubernetes 核心概念
│   ├── Pod / Deployment / Service
│   ├── ConfigMap / Secret
│   └── 健康檢查和自動恢復
├── 容器執行時期
│   ├── containerd
│   ├── CRI-O
│   └── Docker Engine（通過 cri-dockerd）
├── 網路外掛
│   ├── CNI 標準
│   ├── Calico / Flannel / Cilium
│   └── 網路策略
└── 儲存和有狀態應用
    ├── PV / PVC
    ├── StorageClass
    └── StatefulSet

CI/CD 整合
├── GitHub Actions
│   ├── 鏡像建構和推送
│   ├── 安全掃描
│   └── 自動化測試
├── GitLab CI
├── Jenkins Docker 整合
└── Drone

生態工具
├── Buildx（多架構建構）
├── Skopeo（鏡像管理）
├── Podman（替代方案）
└── Buildah（鏡像建構）
```
**學習資源：**

- 本書第 12～21 章：深入篇和實戰篇
- [Kubernetes 官方文件](https://kubernetes.io/docs/)
- [CNCF Trail Map](https://github.com/cncf/trailmap)

**時間投入：**

- 理論學習：15～20 小時
- 實操練習：60～80 小時

**專案實戰：**
```text
項目 1: 安全鏡像建構流程
- 整合 Trivy 掃描
- 鏡像簽名和驗證
- 生成 SBOM 文件

項目 2: 完整監控棧
- 搭建 Prometheus + Grafana
- 組態告警規則
- 效能資料採集和分析

項目 3: CI/CD 流程
- GitHub Actions 或 GitLab CI 組態
- 自動化鏡像建構
- 安全掃描和合規檢查
- 自動化部署到 Kubernetes

項目 4: Kubernetes 叢集部署
- 本地 K3s 或 kind 叢集
- 部署有狀態應用
- 組態持久化儲存
```

#### 第四階段：深入進階（第 13 周以後）

**學習目標：**

- 掌握 Kubernetes 進階特性
- 理解容器執行時期的底層實作
- 能夠設計和最佳化大規模容器平台
- 參與開源專案

**核心內容：**
```text
Kubernetes 進階特性
├── 叢集管理
│   ├── 節點管理和驅逐
│   ├── 叢集自動擴縮容
│   └── 節點親和性和汙點容忍
├── 儲存編排
│   ├── 動態儲存組態
│   ├── 有狀態應用管理（StatefulSet）
│   └── 備份和災難恢復
├── 服務網格（Service Mesh）
│   ├── Istio / Linkerd / Cilium
│   ├── 流量管理
│   └── 可觀測性增強
├── 安全和多租戶
│   ├── RBAC（角色訪問控制）
│   ├── Network Policy 深入
│   ├── Pod Security Standards（Pod Security Admission）
│   └── 准入控制器（Admission Controller）
└── 效能和擴充性
    ├── 大規模叢集最佳化
    ├── 自訂 Operator
    └── 多叢集管理

容器執行時期底層
├── Linux 內核機制
│   ├── Namespace 詳解
│   ├── Cgroup v1 和 v2
│   ├── OverlayFS 和 UnionFS
│   └── SELinux 和 AppArmor
├── 容器執行時期
│   ├── containerd 原始碼閱讀
│   ├── runc 實作
│   ├── gVisor 和 Kata
│   └── Firecracker
└── OCI 標準
    ├── Image Spec
    ├── Runtime Spec
    └── Distribution Spec

DevOps 工程化
├── 大規模叢集管理
│   ├── Helm / Kustomize
│   ├── GitOps（Flux / ArgoCD）
│   └── 組態管理
├── 災難恢復和高可用
│   ├── 多叢集部署
│   ├── 故障轉移
│   └── 備份策略
├── 成本最佳化
│   ├── 資源申請和限制
│   ├── 自動擴縮容
│   └── 成本監控
└── 團隊協作
    ├── GitFlow 工作流
    ├── 程式碼審查
    └── 文件編寫
```
**可以參與的開源專案：**

- [Kubernetes](https://github.com/kubernetes/kubernetes)
- [Cilium](https://github.com/cilium/cilium)
- [Prometheus](https://github.com/prometheus/prometheus)
- [Docker/Moby](https://github.com/moby/moby)

### 知識點依賴關係

圖 A-2 從上到下表示建議的學習順序，同一行並列的藍色主題可以同時學習。

![學習順序：基礎概念、鏡像建構、資料與網路和 Compose、實戰項目、安全與效能和監控、正式環境、Kubernetes、企業級平台設計](./_images/learning-roadmap.svg)

圖 A-2：Docker 學習順序

### 推薦學習資源

官方文件、發布說明和原始碼倉庫見[附錄六：資源連結](resources.md)。

#### 線上課程

- [Docker 官方學習路徑](https://docs.docker.com/learn/)：可以在瀏覽器中完成的入門練習
- [Introduction to Kubernetes（LFS158）](https://training.linuxfoundation.org/training/introduction-to-kubernetes/)：Linux 基金會的 Kubernetes 入門課程
- [Pluralsight](https://www.pluralsight.com/cloud-guru)：提供 Docker、Kubernetes 和雲平台課程，已合併 A Cloud Guru 的內容

#### 書籍推薦

- 《深入淺出 Docker》：Nigel Poulton 著，*Docker Deep Dive* 的中譯本
- 《Kubernetes 權威指南》：系統介紹 Kubernetes 的原理與使用
- 《SRE：Google 運維解密》：介紹大規模生產系統的運維方法

#### 部落格

- [Docker 官方部落格](https://www.docker.com/blog/)
- [Kubernetes 官方部落格](https://kubernetes.io/blog/)
- [CNCF 部落格](https://www.cncf.io/blog/)

### 認證指南

以下費用和考試安排可能調整，報名前請以官網為準。

#### Docker 認證

Docker Certified Associate（DCA）由 Mirantis 負責，考試資訊見[官方頁面](https://training.mirantis.com/certification/dca-certification-exam/)：

- 題目：55 道，包括 13 道選擇題和 42 道逐項判斷選擇題（DOMC）
- 時間：90 分鐘
- 費用：199 美元
- 有效期：2 年
- 及格分數：官方未公布

各領域所佔比例如下：

| 領域 | 比例 |
|------|------|
| 編排 | 25% |
| 鏡像建立、管理和 Registry | 20% |
| 安裝與組態 | 15% |
| 網路 | 15% |
| 安全 | 15% |
| 儲存與卷 | 10% |

其中“編排”主要考查 Swarm，也涉及 Kubernetes 的基本概念。考試還包括 Mirantis 企業版產品的內容，本書沒有涉及，需要另外學習官方大綱列出的資料。

準備建議：

1. 學習本書第 1～11 章，掌握鏡像、容器、網路、儲存和 Compose 的用法；
2. 按照官方大綱，在多節點環境中練習 Swarm 的服務、網路、密鑰和節點管理；
3. 熟練使用 `docker build`、`docker run`、`docker inspect`、`docker service`、`docker stack`、`docker network` 和 `docker volume` 等命令。

#### Kubernetes 認證

Kubernetes 的三項實操認證（CKA、CKAD、CKS）由 CNCF 和 Linux 基金會提供，考試均為 2 小時，線上進行，費用 445 美元，有效期 2 年。考試大綱見 [cncf/curriculum](https://github.com/cncf/curriculum)。

| 認證 | 主要內容 | 及格分數 |
|------|----------|----------|
| [CKA](https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/)（管理員） | 叢集安裝、管理和故障排查 | 66% |
| [CKAD](https://training.linuxfoundation.org/certification/certified-kubernetes-application-developer-ckad/)（應用開發者） | 應用的設計、部署和維護 | 66% |
| [CKS](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/)（安全專家） | 叢集和工作負載安全，報考前必須通過 CKA | 67% |

### 常見面試題與答案要點

#### 基礎概念面試題

**Q1: Docker 容器和虛擬機器有什麼區別？**

要點：

```text
虛擬機器：
- 通過硬體虛擬化執行，擁有獨立的內核和完整的作業系統
- 啟動時間：通常為幾十秒到幾分鐘
- 額外記憶體佔用：通常為數百 MB 到數 GB
- 有虛擬化開銷，大小取決於負載

容器：
- 是宿主機上的行程，與宿主機共享內核
- 啟動時間：通常為幾秒或更短
- 額外記憶體佔用：通常為 MB 級
- 效能接近原生

取捨：容器啟動快、密度高；虛擬機器隔離更強，
可以執行與宿主機不同的內核
```
**Q2: 什麼是 Docker 鏡像？它是如何儲存的？**

要點：

```text
鏡像的組成：
- 一組唯讀的檔案系統層，每層記錄相對前一層的變化
- 一份組態，包括預設命令、環境變數和目標平台等

儲存方式：
- RUN、COPY、ADD 指令建立新的檔案系統層
- 各層按內容摘要標識，多個鏡像可以共用相同的層
- 啟動容器時，在唯讀層之上增加一個可寫層；
  可寫層屬於容器，不屬於鏡像

優點：
- 共用基礎層，減少儲存和傳輸
- 層快取可以加快建構
```
**Q3: 容器如何實作隔離？**

要點：

```text
1. Namespace（隔離可見的資源）：
   - PID：行程
   - Network：網路介面、路由和連接埠
   - Mount：掛載點
   - UTS：主機名
   - IPC：行程間通訊
   - User：使用者和使用者組（Docker 預設不啟用）
   - Cgroup：cgroup 目錄檢視

2. Cgroup（限制資源用量）：
   - CPU、記憶體、磁盤 I/O 和行程數

3. Linux 能力機制：
   - 預設只保留部分 root 權限

4. seccomp：
   - 預設禁止一部分系統呼叫

5. SELinux / AppArmor（強制訪問控制）
```

#### Dockerfile 面試題

**Q4: 如何最佳化 Docker 鏡像大小？**

要點：

```text
1. 選擇合適的基礎鏡像，體積從小到大依次為：
   scratch < alpine:3.24 < python:3.14-slim < python:3.14

2. 多階段建構：
   - 編譯工具只留在建構階段
   - 最終階段只包含執行所需的文件
   - 適用於 Go、Java、Node.js 等項目

3. 在同一條 RUN 指令中清理套件管理器快取：
   apt-get install ... && rm -rf /var/lib/apt/lists/*
   dnf install ... && dnf clean all
   apk add --no-cache ...
   pip install --no-cache-dir ...

4. 不安裝推薦但非必需的包：
   apt-get install --no-install-recommends

5. 使用 .dockerignore：
   避免 COPY . . 把無關檔案複製到鏡像中

6. 去除除錯符號：
   Go: -ldflags="-w -s"
   C/C++: strip binary
```
**Q5: CMD 和 ENTRYPOINT 有什麼區別？**

要點：

```text
CMD：
- 定義容器預設命令
- 容器執行時期可被覆蓋：docker run image_name custom_cmd
- Dockerfile 中有多個 CMD 時，只有最後一個生效

ENTRYPOINT：
- 定義容器執行的程式
- docker run 中鏡像名後面的參數會追加到它之後
- 需要替換時使用 docker run --entrypoint
- CMD 可以為它提供預設參數

推薦用法：
ENTRYPOINT ["python", "app.py"]
CMD ["--port", "8000"]

# 執行 docker run image --debug 會執行：
# python app.py --debug
```

#### 網路和儲存面試題

**Q6: Docker 網路驅動的區別？**

要點：

```text
bridge（預設）：
- 容器連線到宿主機上的虛擬網橋
- 通過連接埠對應對外提供服務
- 自訂 bridge 網路支援用容器名互相訪問

host：
- 容器直接使用宿主機的網路堆疊
- 沒有網路隔離，也不需要連接埠對應，-p 選項不生效

overlay：
- 基於 VXLAN 實作跨主機通信，用於 Swarm
- 預設使用 UDP 4789 連接埠傳輸資料
- 有封裝開銷
- Kubernetes 通常由 CNI 外掛實作跨主機網路

macvlan / ipvlan：
- 容器直接使用物理網路中的 IP 地址
- macvlan 為每個容器分配獨立的 MAC 地址，
  ipvlan 的容器共用父介面的 MAC 地址
- 用於與物理網路整合

none：
- 只有迴環介面，不能訪問外部網路
```
**Q7: Volume 和 Bind Mount 有什麼區別？**

要點：

```text
Volume：
- 由 Docker 建立和管理
- 在 Linux 上預設位於 /var/lib/docker/volumes/
- 不依賴宿主機的目錄結構
- 可以通過卷驅動使用遠端儲存
- 適合儲存資料庫等需要持久化的資料

Bind Mount：
- 掛載宿主機上的指定目錄或文件
- 依賴宿主機的目錄結構和檔案權限
- 容器可以修改宿主機上的文件
- 適合在開發時掛載原始碼、在部署時掛載組態檔

tmpfs：
- 資料只保存在記憶體中，容器停止後丟失
- 適合臨時檔案和不應寫入磁盤的敏感資料
```

#### 安全和生產面試題

**Q8: 如何提高 Docker 安全性？**

要點：

```text
鏡像安全：
- 使用官方鏡像或可信鏡像源
- 定期掃描漏洞（Trivy/Grype）
- 鏡像簽名驗證（Cosign）
- 生成和管理 SBOM

容器執行：
- 以非 root 使用者執行
- 使用唯讀根檔案系統（--read-only）
- 移除不需要的 Linux 能力（--cap-drop）
- 限制記憶體、CPU 和行程數
- 啟用 seccomp，以及 AppArmor 或 SELinux

宿主機安全：
- 遠端訪問 API 時使用 SSH 或雙向 TLS 認證
- 不把 /var/run/docker.sock 掛載到容器中
- 使用 rootless 模式
- 定期更新 Docker

網路安全：
- 用自訂網路隔離不同的應用
- 只發布必要的連接埠，內部服務綁定到 127.0.0.1
```
**Q9: 容器被 OOM 殺死，如何診斷和解決？**

要點：

```text
診斷：
1. 檢查容器是否發生過記憶體不足：
   docker inspect --format '{{.State.OOMKilled}}' <container>

2. 查看宿主機內核記錄：
   sudo dmesg -T | grep -i 'out of memory'

3. 監控記憶體使用：
   docker stats <container>
   docker top <container> -eo pid,rss,args

解決：
1. 檢查應用是否存在記憶體洩漏：
   使用記憶體分析工具（如 Java 的 heap dump、Go 的 pprof）

2. 讓執行時期的堆上限低於容器的記憶體限制：
   Java: -XX:MaxRAMPercentage
   Node.js: --max-old-space-size

3. 確認用量合理後，增加記憶體限制：
   docker update -m 2g --memory-swap 2g <container>
   （已有的記憶體與 swap 合計上限小於新的記憶體限制時，
   只修改 -m 會報錯）
```
**Q10: 如何在 CI/CD 中整合 Docker？**

要點：

```text
建構和測試：
- 由 push 或合併請求觸發
- 執行單元測試
- 用 docker build 建構鏡像，以 Git 提交雜湊和版本號作為標記
- 用 Trivy 等工具掃描漏洞

發布：
- 將鏡像推送到 Registry，記錄鏡像摘要
- 生成並保存 SBOM 和建構來源證明
- 用 Cosign 對鏡像摘要簽名

部署：
- 驗證鏡像簽名
- 在部署組態中引用鏡像摘要
- 由 Argo CD、Flux 等工具同步到叢集

監控：
- 收集記錄和指標，例外時告警
- 出現問題時回滾到上一個鏡像摘要
```

### 學習進度追蹤範本

```markdown
# Docker 學習進度追蹤

## 第一階段：基礎入門
- [ ] 學完第 1～3 章
- [ ] 完成基礎命令練習
- [ ] 建立第一個鏡像並推送到 Docker Hub

## 第二階段：核心開發
- [ ] 學完第 4～11 章
- [ ] 用多階段建構將一個 Web 應用容器化
- [ ] 用 Compose 部署包含資料庫的多容器應用
- [ ] 完成一次資料卷的備份和恢復

## 第三階段：生產最佳化
- [ ] 學完第 12～21 章
- [ ] 為鏡像增加漏洞掃描和簽名
- [ ] 搭建監控和記錄系統
- [ ] 組態 CI/CD 流程
- [ ] 在本地 Kubernetes 叢集中部署應用

## 第四階段：深入進階
- [ ] 學習 Kubernetes 進階特性和服務網格
- [ ] 研究容器執行時期的底層實作
- [ ] 參與開源專案

## 證書目標（可選）
- [ ] DCA
- [ ] CKA
- [ ] CKAD
```

### 快速參考速查表

下面列出最常用的命令，完整列表見[附錄三](command/docker.md)。

```bash
# 鏡像管理
docker build -t image:tag .               # 建構鏡像
docker images                             # 列出鏡像
docker rmi image:tag                      # 刪除鏡像
docker tag source:tag target:tag          # 為鏡像新增標記
docker push registry/image:tag            # 推送鏡像
docker pull image:tag                     # 拉取鏡像
docker history image:tag                  # 查看鏡像歷史
docker inspect image:tag                  # 查看鏡像詳情

# 容器管理
docker run [OPTIONS] image                # 建立並啟動容器
docker ps [-a]                            # 列出執行中的（全部）容器
docker stop/start/restart container       # 停止、啟動或重啟容器
docker rm container                       # 刪除已停止的容器
docker logs [-f] container                # 查看記錄
docker exec -it container cmd             # 在執行中的容器內執行命令
docker inspect container                  # 查看容器詳情
docker stats [container]                  # 查看資源使用

# 網路管理
docker network ls                         # 列出網路
docker network create name                # 建立網路
docker network connect name container     # 將容器連線到網路
docker network inspect name               # 查看網路詳情

# 卷管理
docker volume ls                          # 列出卷
docker volume create name                 # 建立卷
docker volume rm name                     # 刪除卷
docker volume inspect name                # 查看卷詳情

# Docker Compose
docker compose up [-d]                    # 建立並啟動服務
docker compose down                       # 停止並刪除容器和網路
docker compose ps                         # 列出服務的容器
docker compose logs [-f] [service]        # 查看記錄
docker compose exec service cmd           # 在服務的容器中執行命令
docker compose build                      # 建構服務鏡像
```
