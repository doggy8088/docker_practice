## 本章小結

本章介紹了 Docker Hub 的使用、私有倉庫的搭建以及 Nexus 3 等企業級方案。

| 功能 | 說明 |
|------|------|
| **官方映象** | 優先使用的基礎映象 |
| **拉取限制** | 匿名 100 次/6h，登入 200 次/6h |
| **安全** | 推薦開啟 2FA 並使用 Access Token |
| **自動化** | 支援 Webhooks；自動建立已棄用，建議改用 CI 建立並推送 |

### 延伸閱讀

- [私有倉庫](6.2_registry.md)：搭建自己的 Registry
- [映象加速器](../03_install/3.9_mirror.md)：加速下載
---

> 📝 **發現錯誤或有改進建議？** 歡迎送出 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
