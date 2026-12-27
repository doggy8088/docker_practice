## 本章小結

本章介紹了 Docker 的三種資料管理方式：資料卷 (Volume)、繫結掛載 (Bind Mount) 和 tmpfs 掛載。

| 方式 | 特點 | 適用場景 |
|------|------|---------|
| **資料卷 (Volume)** | Docker 管理，生命週期獨立於容器；空卷首次掛載時複製鏡像中的文件 | 資料庫、應用資料（推薦正式環境） |
| **繫結掛載 (Bind Mount)** | 掛載宿主機上的目錄或文件，遮住鏡像中的內容 | 開發環境、組態檔、記錄 |
| **tmpfs 掛載** | 儲存在記憶體中，計入容器記憶體限制，容器停止即消失。啟用交換空間時，資料可能寫入磁盤 | 臨時敏感資料、高速快取 |

| 操作 | 命令 |
|------|------|
| 建立資料卷 | `docker volume create name` |
| 列出資料卷 | `docker volume ls` |
| 查看詳情 | `docker volume inspect name` |
| 刪除資料卷 | `docker volume rm name` |
| 清理未使用的匿名卷 | `docker volume prune`（加 `-a` 包括命名卷） |
| 掛載資料卷 | `-v name:/path` 或 `--mount source=name,target=/path` |

### 延伸閱讀

- [資料卷](8.1_volume.md)：Docker 管理的持久化儲存
- [繫結掛載](8.2_bind-mounts.md)：掛載宿主機目錄
- [tmpfs 掛載](8.3_tmpfs.md)：記憶體中的臨時儲存
- [儲存驅動](../12_implementation/12.4_ufs.md)：Docker 儲存的底層原理
- [Compose 資料管理](../11_compose/11.5_compose_file.md)：Compose 中的掛載組態
---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
