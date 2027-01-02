## 本章小結

| 平台 | 推薦方式 | 說明 |
|------|---------|------|
| **Ubuntu/Debian** | Docker 官方 APT 倉庫 | 先卸載發行版自帶的衝突軟體套件 |
| **Fedora、CentOS Stream、Rocky Linux、AlmaLinux** | Docker 官方 RPM 倉庫 | 各發行版使用不同的倉庫地址，安裝後需手動啟動服務 |
| **Raspberry Pi** | Docker 的 Debian 倉庫 | 64 位系統使用 `arm64`，ARMv7 的 32 位系統使用 `armhf` |
| **離線環境** | 本地 RPM 包或本地倉庫 | 聯網機器與目標機的發行版、版本和架構須一致 |
| **macOS** | Docker Desktop | 規模較大的企業和政府機構需付費訂閱 |
| **Windows 10/11** | Docker Desktop（預設使用 WSL 2） | 許可條件與 macOS 版相同 |

在 Linux 上，Docker 發布的連接埠可能繞過 `ufw` 和 `firewalld` 的規則。只供本機訪問的連接埠應綁定到回環地址。`docker` 組成員可以獲得 `root` 權限，只應把有權管理主機的使用者加入該組。

### 安裝後驗證

```bash
$ docker version
$ docker run --rm hello-world
```

### 延伸閱讀

- [鏡像加速器](3.9_mirror.md)：解決國內拉取鏡像慢的問題
- [開啟實驗特性](3.10_experimental.md)：啟用守護行程的實驗特性
- [Docker Hub](../06_repository/6.1_dockerhub.md)：官方鏡像倉庫
---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
