## 本章小結

Docker 的安全依靠多層機制共同實作，任何一層都可能因漏洞或組態不當而失效。

| 維度 | 關鍵措施 |
|------|---------|
| **內核隔離** | 及時更新內核、Docker Engine 和 runc；用 Cgroups 限制資源用量；按威脅模型選用 `userns-remap` |
| **守護行程** | 不開放無認證的 TCP 連接埠，遠端訪問使用 SSH 或 TLS 雙向認證；不把 `docker.sock` 掛載到容器中；優先評估 Rootless 模式 |
| **容器權限** | 以非 root 使用者執行；使用 `--cap-drop ALL` 並按需新增能力；啟用 `no-new-privileges` 和 `--read-only`；避免 `--privileged` |
| **執行時期防護** | 保留預設的 Seccomp 和 AppArmor / SELinux 限制，自訂時以預設組態為基礎 |
| **網路隔離** | 將無關應用放在不同的自訂網路中，只發布必要的連接埠 |
| **鏡像安全** | 固定基礎鏡像的版本和摘要；定期掃描漏洞；保存 SBOM；用 Cosign 或 Notation 簽名，並在部署時驗證 |

執行不受信任的程式碼時，應考慮使用 gVisor 或 Kata Containers 進一步隔離。

---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
