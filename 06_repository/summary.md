## 本章小結

本章介紹了 Docker Hub 的使用、用 Registry 搭建私有倉庫，以及用 Nexus 3 統一管理鏡像和軟體套件。

| 主題 | 要點 |
|------|------|
| **選擇鏡像** | 優先使用官方鏡像 |
| **拉取限制** | 匿名使用者每 6 小時 100 次，Personal 帳戶每 6 小時 200 次 |
| **帳戶安全** | 啟用 2FA，用訪問令牌登入，令牌通過標準輸入傳入 |
| **自動化** | 可以使用 Webhooks；自動建構已棄用，改用 CI 建構並推送鏡像 |
| **本機實驗** | `registry:3` 預設沒有認證和 TLS。啟動容器時，應把連接埠綁定到 `127.0.0.1`，只供本機訪問 |
| **多機訪問** | 為 Registry 組態 TLS 和 `htpasswd` 認證，客戶端信任自建 CA |
| **Nexus 3** | 啟用 Docker Bearer Token Realm，按倉庫授權，經 NGINX 提供 HTTPS |

### 延伸閱讀

- [鏡像加速器](../03_install/3.9_mirror.md)：加速下載
- [獲取鏡像](../04_image/4.1_pull.md)：標記與摘要的用法
---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
