## 本章小結

**鏡像和執行時期有統一的 OCI 規範，因此可以按用途組合不同工具，而不必替換已有的鏡像。**

| 項目 | 用途 | 要點 |
|------|------|------|
| **Fedora CoreOS** | 容器作業系統 | 由 Ignition 在首次啟動時組態，之後自動更新，可以回滾 |
| **Podman** | 執行和管理容器 | 無守護行程，支援 Rootless 和 Pod，用 Quadlet 接入 systemd |
| **Buildah** | 建構鏡像 | 支援 Dockerfile，也可以用 Shell 指令碼逐步建構 |
| **Skopeo** | 檢查和複製鏡像 | 直接操作鏡像倉庫，複製多平台鏡像時使用 `--all` |
| **containerd** | 管理容器生命週期 | Docker Engine 的底層元件，也可以通過 CRI 直接供 Kubernetes 使用 |
| **Kata Containers、gVisor** | 加強隔離 | 分別使用輕量級虛擬機器和使用者態內核，適合執行不可信程式碼 |
| **Wasm** | 新型工作負載 | 與 Linux 容器互補，經 containerd shim 執行；Docker Desktop 的內建支援已棄用 |

### 延伸閱讀

- [底層實作](../12_implementation/README.md)：容器技術的內核基礎
- [安全](../18_security/README.md)：容器安全實踐

---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
