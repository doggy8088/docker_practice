## 本章小結

**Docker Compose 用一個 YAML 檔案定義多容器應用的服務、網路和資料卷，並用一組命令管理整個項目。**

| 概念 | 要點 |
|------|------|
| **服務與項目** | 服務 (service) 對應一組相同組態的容器，項目 (project) 由一組關聯的服務組成 |
| **版本** | Compose 是 Docker CLI 外掛，通過 `docker compose` 使用 |
| **範本檔案** | 推薦命名為 `compose.yaml`，用 `docker compose config -q` 校驗 |
| **啟動與更新** | `docker compose up -d` 啟動專案，組態或鏡像變化時重建容器 |
| **狀態與記錄** | `docker compose ps` 和 `docker compose logs` |
| **停止與清理** | `docker compose down` 移除容器和網路，預設保留命名卷 |
| **啟動順序** | `depends_on` 簡寫只保證啟動順序；等待就緒需配合 `healthcheck` 和 `service_healthy` |
| **敏感資訊** | 不寫入 Compose 文件；用變數插值引用 `.env`，或用 `secrets` 掛載為文件 |
| **實戰範例** | Django、Rails 和 WordPress 均由應用與資料庫兩個服務組成；LNMP 參考開源專案 |

### 延伸閱讀

- [Compose 範本檔案](11.5_compose_file.md)：各組態項的用法
- [Compose 命令說明](11.4_commands.md)：常用命令與選項
- [網路組態](../09_network/README.md)：Docker 網路基礎
- [資料管理](../08_data/README.md)：資料卷管理
---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
