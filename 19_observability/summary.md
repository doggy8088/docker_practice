## 本章小結

**可觀測性系統應能發現問題、發出告警並幫助定位原因，其自身的資料保留、儲存容量和存取權限也需要管理。**

* **指標監控**：Prometheus 抓取 node-exporter 和 cAdvisor 的指標，Grafana 負責展示，Alertmanager 負責發送告警。
* **記錄管理**：Fluentd 接收 Docker 記錄驅動轉發的記錄並寫入 Elasticsearch，再通過 Kibana 查詢；本例的索引模板只對新建且匹配 `docker-*` 的索引套用 ILM 刪除策略，已有索引需另行處理。
* **效能診斷**：先根據指標區分記憶體、CPU 和網路問題，再調整資源限制或修改應用。

### 上線前檢查清單

* Prometheus、Grafana 和 Elasticsearch 的資料目錄已持久化，指標和記錄都設定了保留期。
* Prometheus 的抓取目標全部為 `UP`，能查詢到帶容器名稱的指標。
* 至少有一條告警經 Alertmanager 送達接收端，並經過實際觸發驗證。
* Kibana 能查詢到最新記錄；介面例外時，可以直接用 Elasticsearch API 核對。
* 各元件的連接埠未暴露到公網，並已啟用認證。
* 未集中採集記錄的容器使用了帶輪轉的記錄驅動。

---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
