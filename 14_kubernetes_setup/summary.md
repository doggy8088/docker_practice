## 本章小結

**生產叢集通常用 kubeadm 或成熟的發行版部署，本地開發和測試可以選用 Docker Desktop、Kind 或 K3s。**

| 部署方式 | 適用場景 | 特點 |
|---------|---------|------|
| **kubeadm + containerd** | 正式環境 | 官方的叢集部署工具，需自行安裝 CNI 外掛 |
| **kubeadm + Docker** | 維護歷史環境 | 需額外安裝 cri-dockerd |
| **Docker Desktop** | 本地開發 | 在設定頁面啟用，可選單節點或多節點 |
| **Kind** | 本地測試、CI | 用容器作為節點，建立和刪除快 |
| **K3s** | 邊緣計算、物聯網 | 單個二進位檔案，資源佔用少 |
| **手動部署** | 學習原理 | 用 systemd 逐個管理元件 |

叢集建好後，日常操作使用 `kubectl`，需要圖形介面時使用 Headlamp。

### 延伸閱讀

- [容器編排基礎](../13_kubernetes_concepts/README.md)：Kubernetes 核心概念
- [視覺化管理介面](14.7_dashboard.md)：Headlamp 與歷史 Dashboard 遷移參考
- [kubectl](14.8_kubectl.md)：命令列工具使用指南
---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
