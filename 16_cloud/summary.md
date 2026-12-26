## 本章小結

**選擇雲上容器服務時，先確定是否需要 Kubernetes，再確定由誰管理節點。**

* **服務型別**：託管 Kubernetes 由雲廠商維護控制平面；容器實例服務不需要管理伺服器；鏡像倉庫負責儲存鏡像並控制訪問。
* **騰訊雲與阿里雲**：基本流程都是推送鏡像、建立拉取憑證，再部署應用。TCR 和 ACR 的個人版不提供 SLA，正式環境應使用企業版。
* **亞馬遜雲**：EKS 和 ECS 負責編排，Fargate 提供免管理的計算資源，ECR 儲存鏡像。
* **多雲部署**：災備、多活和混合雲的成本與複雜度不同，應根據可接受的中斷時間和資料丟失量選擇。

---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
