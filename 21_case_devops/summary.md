## 本章小結

**流水線只建構一次鏡像，各環境部署同一個鏡像。**

* 用 commit hash 標識鏡像版本，便於追溯；各環境的組態放在鏡像之外。
* 第三方 action 固定到完整 commit SHA，流水線預設只授予讀權限，密鑰由平台的 Secret 注入。
* 能夠訪問 Docker socket 或以特權模式執行的 runner 可以控制宿主機，只應執行可信程式碼。
* 用 Compose 或 Dev Containers 執行開發容器，可以統一團隊的工具鏈和系統依賴。
* 多階段建構讓 Go、Rust 應用的最終鏡像只包含執行所需的文件；資料庫鏡像要組態資料卷、初始化指令碼和健康檢查。
---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
