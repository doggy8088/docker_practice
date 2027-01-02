## 本章小結

**使用 Kubernetes 時，使用者宣告應用的期望狀態，控制平面負責排程和維持該狀態，工作節點負責執行容器。**

| 概念 | 要點 |
|------|------|
| **Pod** | 最小排程單位，包含一個或多個共享網路、可共享儲存卷的容器 |
| **Deployment** | 管理無狀態應用的 Pod 副本，支援滾動更新和回滾 |
| **StatefulSet** | 管理有狀態應用，提供穩定的網路標識和持久化儲存 |
| **DaemonSet** | 在每個節點執行一個 Pod 副本，適用於記錄、監控等場景 |
| **Job/CronJob** | 執行一次性或定時任務，失敗時按設定次數重試 |
| **Service** | 為 Pod 提供穩定的網路訪問入口和負載平衡 |
| **Gateway API/Ingress** | 按域名和路徑路由 HTTP/HTTPS 流量，新項目建議用 Gateway API |
| **PV/PVC** | 使資料的生命週期獨立於 Pod |
| **Namespace** | 劃分資源名稱的作用範圍，配合 RBAC、配額和網路策略實作隔離 |
| **ConfigMap/Secret** | 管理組態與敏感資訊 |
| **HPA** | 根據 CPU 等指標自動調整 Pod 數量 |
| **Pod Security Standards** | 按命名空間限制 Pod 的權限 |
| **Helm** | 以 Chart 封裝、安裝和回滾應用 |
| **控制平面節點** | 執行 API Server、Scheduler、Controller Manager，通常也執行 etcd |
| **工作節點** | 執行 kubelet、容器執行時期，通常還有 kube-proxy |

### 延伸閱讀

- [部署 Kubernetes](../14_kubernetes_setup/README.md)：搭建 Kubernetes 叢集
- [Etcd](../15_etcd/README.md)：Kubernetes 使用的分佈式儲存
- [底層實作](../12_implementation/README.md)：容器技術原理
---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
