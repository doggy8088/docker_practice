## 本章小結

**etcd 用 Raft 演算法在多個成員間複製鍵值資料，為分佈式系統提供強一致的組態儲存和服務發現。**

| 概念 | 要點 |
|------|------|
| **定位** | 分佈式鍵值資料庫，Kubernetes 用它保存叢集狀態 |
| **安裝** | 可使用二進位檔案、Docker 鏡像或 Homebrew；`2379` 連接埠服務客戶端，`2380` 連接埠用於成員通信 |
| **叢集** | 建議組態 3 或 5 個投票成員。超過半數的投票成員可用時，叢集才能寫入 |
| **鍵空間** | 扁平結構，沒有目錄，可按前綴讀取 |
| **etcdctl** | 訪問執行中的服務：讀寫鍵值、管理成員、保存快照 |
| **etcdutl** | 直接處理資料檔案：檢查和恢復快照、離線整理碎片 |
| **安全** | 正式環境應啟用 TLS 和客戶端證書認證 |

### 延伸閱讀

- [容器編排基礎](../13_kubernetes_concepts/README.md)：Kubernetes 如何使用 etcd
- [部署 Kubernetes](../14_kubernetes_setup/README.md)：kubeadm 等工具會自動部署 etcd
---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
