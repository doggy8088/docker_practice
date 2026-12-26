# 第十九章 容器監控與記錄

容器隨時可能被重建，只存在容器內的記錄和執行狀態也會隨之丟失。本章以 Docker 和 Compose 環境為例，介紹如何集中採集指標與記錄，並據此告警和排查效能問題。Kubernetes 通常改用 Prometheus Operator 和以 DaemonSet 部署的記錄採集器，本章不展開。

## 本章內容

* [19.1 Prometheus](19.1_prometheus.md)
  * 用 Prometheus、Grafana、node-exporter 和 cAdvisor 採集並展示指標，用 Alertmanager 發送告警。

* [19.2 EFK 記錄套件](19.2_elk.md)
  * 用 Fluentd、Elasticsearch 和 Kibana 收集、檢索記錄，並自動刪除過期索引。

* [19.3 容器效能最佳化與故障診斷](19.3_performance_optimization.md)
  * 用指標和命令列工具定位 OOM、CPU 限流與網路問題，並減小鏡像體積。
