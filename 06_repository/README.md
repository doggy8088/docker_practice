# 第六章 訪問倉庫

倉庫 (`Repository`) 是集中存放鏡像的地方。

與之容易混淆的是註冊伺服器 (`Registry`)。註冊伺服器是管理倉庫的服務，一個註冊伺服器上可以有多個倉庫，每個倉庫可以存放同一鏡像的多個版本，用標記區分。例如在 `docker.io/library/ubuntu` 中，`docker.io` 是註冊伺服器地址，`library/ubuntu` 是倉庫名。

大部分時候，並不需要嚴格區分這兩個概念。

## 版本號說明

- **Distribution（Docker Registry）**：本章使用 Distribution 3.x，即 `registry:3` 鏡像。它的預設組態檔路徑與 2.x 不同，從 `registry:2` 升級時需要相應調整。
- **Nexus 3**：本章使用 `sonatype/nexus3:3.99.2`。
- **鏡像標記**：推送到倉庫的鏡像應寫明版本號（如 `myapp:v1.0.0`），不要依賴 `latest`。

## 何時需要私有倉庫

**開源專案或個人學習**：Docker Hub 的公開倉庫已經夠用，不必自建。

**開發團隊**：鏡像中包含不能公開的程式碼，或者需要訪問控制和審計時，應使用私有倉庫。雲廠商提供的託管鏡像倉庫無需自行運維，也可以自行部署 Harbor 等方案。

**企業級部署**：除訪問控制外，還要考慮高可用、備份和災難恢復，宜選擇功能更完整的 Harbor 或 Nexus 3，不要只部署一個簡單的 Registry。注意 Nexus 3 的高可用部署只在付費的 Pro 版中提供。

本章依次介紹：

- Docker Registry：最小化部署，適合本機實驗
- 私有倉庫進階組態：為 Registry 新增認證和 HTTPS
- Nexus 3：統一管理鏡像和其他軟體套件，支援權限管理

## 本章內容

* [Docker Hub](6.1_dockerhub.md)
* [私有倉庫](6.2_registry.md)
* [私有倉庫進階組態](6.3_registry_auth.md)
* [Nexus 3](6.4_nexus3_registry.md)
