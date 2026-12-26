## 本章小結

**Docker 把應用及其依賴封裝成鏡像，讓開發、測試和正式環境執行同一份交付物。**

- 用 Dockerfile 描述鏡像，`docker build` 建構鏡像，`docker run` 啟動容器，構成最基本的工作流程。
- 容器共享宿主機內核，依靠 Namespace、Cgroups 和 Union FS 實作資源隔離、資源限制和分層儲存。與虛擬機器相比，容器通常啟動更快、開銷更小，但隔離性較弱。
- Docker 推動了容器格式和執行時期的標準化 (OCI)，帶動了容器生態的發展。
- 鏡像便於持續交付、遷移和部署微服務；需要強隔離或特殊內核的應用、傳統 Windows 應用和桌面應用，不宜首選容器。

---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
