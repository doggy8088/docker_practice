# 第十三章 容器編排基礎

Kubernetes 是 Google 發起的開源容器編排系統，可以執行在公有云和私有資料中心。使用者宣告應用的期望狀態，Kubernetes 負責排程容器並管理其整個生命週期。

Kubernetes 的最小排程單位是 `Pod`。一個 Pod 包含一個或多個緊密協作的容器，它們共享網路命名空間和 IP，也可以共享儲存卷。

在 Docker 中，一份 `docker-compose.yml` 可以同時描述應用及其對外連接埠；在 Kubernetes 中，`Deployment` 管理應用的 Pod 副本，`Service` 為這些 Pod 提供穩定的訪問入口，`Ingress` 或 Gateway API 再把叢集外的 HTTP 流量轉發到 Service。

本章分為 5 節：

* [簡介](13.1_intro.md)
* [基本概念](13.2_concepts.md)
* [架構設計](13.3_design.md)
* [進階特性](13.4_advanced.md)
* [實戰練習](13.5_practice.md)
