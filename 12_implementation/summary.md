## 本章小結

Docker 由 dockerd 接收請求，經 containerd 和 shim 呼叫 runc 建立容器。隔離、資源限制和分層儲存依靠以下內核機制：

| 技術 | 作用 | 要點 |
|------|------|------|
| **Namespace** | 資源隔離 | 預設建立 PID、NET、MNT、UTS、IPC；cgroup v2 主機上還有 Cgroup，Engine 29.5 起在支援的內核上還有 Time；USER 預設**不**啟用 |
| **Cgroups** | 資源限制 | 限制 CPU、記憶體、磁盤 I/O、行程數，預設不設限制 |
| **Union FS** | 分層儲存 | 唯讀鏡像層加可寫容器層，修改時寫時複製；Engine 29 新安裝預設使用 containerd 鏡像儲存，升級的環境繼續使用 overlay2 |

| Namespace | 隔離內容 | 一句話說明 |
|-----------|---------|-----------|
| PID | 行程 ID | 容器有自己的行程樹 |
| NET | 網路 | 容器有自己的 IP 和連接埠，bridge 網路通過 veth pair 接入網橋 |
| MNT | 檔案系統 | 容器有自己的根目錄 |
| UTS | 主機名 | 容器有自己的 hostname |
| IPC | 行程間通訊 | 容器間 IPC 隔離 |
| USER | 使用者 ID | 啟用 `userns-remap` 後，容器 root 對應為宿主機非特權使用者 |

| 資源 | 限制參數 | 範例 |
|------|---------|------|
| **記憶體** | `-m` | `-m 512m` |
| **CPU 用量上限** | `--cpus` | `--cpus=1.5` |
| **CPU 綁定** | `--cpuset-cpus` | `--cpuset-cpus="0,1"` |
| **磁盤 I/O** | `--device-write-bps` | `--device-write-bps /dev/sda:10mb` |
| **行程數** | `--pids-limit` | `--pids-limit=100` |

### 延伸閱讀

- [安全](../18_security/README.md)：容器安全實踐
- [鏡像](../02_basic_concept/2.1_image.md)：理解鏡像分層
- [容器](../02_basic_concept/2.2_container.md)：容器儲存層
- [建構鏡像](../04_image/4.5_build.md)：Dockerfile 層的建立
---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
