# 第十四章 部署 Kubernetes

Kubernetes 可以執行在本地主機（Ubuntu、Debian、RHEL、CentOS Stream、Fedora 等）上，也可以直接使用雲端服務（[騰訊雲 TKE](https://cloud.tencent.com/product/tke)、[阿里雲 ACK](https://cn.aliyun.com/product/ack)、[百度雲](https://cloud.baidu.com/product/cce.html)等）。

本章以 Kubernetes 1.38 為準，介紹以下部署方式和管理工具；部分工具尚不支援 1.38，相應小節會註明其支援的版本。

* [使用 kubeadm 部署（CRI 使用 containerd）](14.1_kubeadm.md)
  * Kubernetes 也支援 CRI-O 等符合 CRI 的執行時期；本章以 containerd 為主。
* [使用 kubeadm 部署（使用 Docker）](14.2_kubeadm-docker.md)
* [在 Docker Desktop 使用](14.3_docker-desktop.md)
* [Kind - Kubernetes IN Docker](14.4_kind.md)
* [K3s - 輕量級 Kubernetes](14.5_k3s.md)
* [一步步部署 Kubernetes 叢集](14.6_systemd.md)
* [視覺化管理介面：Headlamp 與歷史 Dashboard](14.7_dashboard.md)
* [Kubernetes 命令列 kubectl](14.8_kubectl.md)

企業正式環境中還有兩個常見的部署工具：

* **[KubeKey](https://github.com/kubesphere/kubekey)**：KubeSphere 社群開源的叢集部署工具，已通過 CNCF Kubernetes 一致性認證，支援線上和離線部署單節點、多節點及高可用叢集。
* **[RKE2](https://docs.rke2.io/)**：SUSE Rancher 出品的安全加固型 Kubernetes 發行版，預設組態可通過大多數 CIS 基準檢查，支援 SELinux，並預設定時建立 etcd 快照，適合對安全合規要求較高的場景。
