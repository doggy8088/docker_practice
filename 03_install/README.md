# 第三章 安裝 Docker

本章介紹如何在 Linux、macOS 和 Windows 10/11 上安裝 Docker。各平台的完整說明見 Docker 官方[安裝指南](https://docs.docker.com/get-started/get-docker/)。

Docker Engine 有 `stable` 和 `test` 兩個更新頻道。`test` 頻道包含預發布版本，`test.docker.com` 指令碼預設使用該頻道，只應在測試環境中使用。

## 安裝方式選擇指南

### 正式環境 vs 開發環境

**生產伺服器**從 Docker 官方 APT 或 RPM 倉庫安裝，便於固定版本，並通過套件管理器獲取安全更新。升級前先在測試環境驗證。Docker Engine 由 Moby 專案維護者和社群支援，Docker 公司[不為它提供技術支援](https://docs.docker.com/engine/install/#support)。

**開發環境**按作業系統選擇：

- Linux 同樣優先使用官方倉庫，一次性測試環境可以使用 `get.docker.com` 指令碼；
- macOS 和 Windows 使用 Docker Desktop，規模較大的企業和政府機構需要付費訂閱。

### 國內使用者的網路最佳化建議

安裝軟體套件和拉取鏡像使用不同的伺服器，需要分別組態：

- **安裝軟體套件**：訪問 `download.docker.com` 較慢時，可以改用[清華大學](https://mirrors.tuna.tsinghua.edu.cn/help/docker-ce/)、騰訊雲（`https://mirrors.cloud.tencent.com/docker-ce`）等軟體源鏡像，把後文命令中的 `https://download.docker.com` 換成鏡像地址。使用 RPM 倉庫時，還要替換 `/etc/yum.repos.d/docker-ce.repo` 中的地址。各鏡像覆蓋的發行版和同步進度不同，安裝前先確認其中有所需版本。
- **拉取鏡像**：安裝完成後，按 [3.9 鏡像加速器](3.9_mirror.md)組態。

## 詳細安裝指南

* [Ubuntu](3.1_ubuntu.md)
* [Debian](3.2_debian.md)
* [Fedora](3.3_fedora.md)
* [CentOS](3.4_centos.md)（含 Rocky Linux、AlmaLinux）
* [Raspberry Pi](3.5_raspberry-pi.md)
* [Linux 離線安裝](3.6_offline.md)
* [macOS](3.7_mac.md)
* [Windows 10/11](3.8_windows.md)
* [鏡像加速器](3.9_mirror.md)
* [開啟實驗特性](3.10_experimental.md)
