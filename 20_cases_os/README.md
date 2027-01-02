# 第二十章 實戰案例 - 作業系統

作業系統鏡像多用作建構其他鏡像的基礎。選定哪一個，就決定了可用的軟體套件、鏡像體積和安全更新的期限。本章依次介紹 BusyBox、Alpine、Debian、Ubuntu、CentOS 和 Fedora 鏡像，並說明 CentOS Linux 停止維護後可用的替代鏡像。

## 版本說明

- 範例使用主版本或次版本標記，如 `alpine:3.24`、`ubuntu:26.04`。不使用 `latest`，因為它會隨新版本發布指向另一個系統版本。
- 標記固定後，鏡像內容仍會隨安全更新變化。正式環境應固定到具體版本和摘要 (digest)，並定期更新。

## 常用作業系統鏡像對比

表中大小是 linux/amd64 鏡像壓縮後的下載量，取自 Docker Hub，解壓後佔用的磁盤空間更大。

| 鏡像 | 壓縮後大小 | C 庫 | 套件管理器 | 適用場景 |
|------|------|------|--------|------|
| `busybox:1.38` | 2.2 MB | glibc | 無 | 臨時除錯、執行靜態編譯的程式 |
| `alpine:3.24` | 3.9 MB | musl | `apk` | 對體積敏感、依賴支援 musl 的應用 |
| `debian:13-slim` | 29.9 MB | glibc | `apt` | 通用應用 |
| `ubuntu:26.04` | 42.2 MB | glibc | `apt` | 通用應用，需要較長維護期 |
| `almalinux:10` | 69.4 MB | glibc | `dnf` | 需要與 RHEL 相容的應用 |
| `fedora:45` | 71.9 MB | glibc | `dnf` | 需要較新軟體版本的開發和測試 |

選擇時先看依賴：應用或其依賴只提供 glibc 二進制時，不要選 Alpine。依賴滿足後，選預裝軟體較少的鏡像，下載更快，需要修補的漏洞也更少。最後核對維護期，在基礎鏡像停止維護之前完成升級。

## 章節內容導覽

* [Busybox](20.1_busybox.md) — 整合常用命令的精簡工具箱
* [Alpine](20.2_alpine.md) — 使用 musl libc 的輕量級發行版
* [Debian Ubuntu](20.3_debian.md) — 使用 glibc 和 `apt` 的通用發行版
* [CentOS Fedora](20.4_centos.md) — RHEL 系發行版，以及 CentOS Linux 的替代鏡像
* [本章小結](summary.md)
