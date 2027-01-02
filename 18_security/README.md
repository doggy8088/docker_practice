# 第十八章 安全

本章介紹 Docker 的安全機制，以及如何加固守護行程、容器和鏡像。

## 容器安全的本質

容器共享宿主機內核，隔離性弱於擁有獨立內核的虛擬機器，因此需要組合多種機制來限制容器的權限。

圖 18-1 用藍色標出兩者的隔離邊界。

![虛擬機器以虛擬機器管理程式為隔離邊界，容器以宿主機內核的多種機制為隔離邊界](./_images/container-isolation.svg)

圖 18-1：虛擬機器與容器的隔離邊界

## 本章內容

* [內核命名空間](18.1_kernel_ns.md)
  * 命名空間的安全作用與侷限、近年的逃逸漏洞，以及 User Namespace 的組態。

* [控制組](18.2_control_group.md)
  * 通過 Cgroups 限制資源用量，防止資源耗盡攻擊。

* [伺服器端防護](18.3_daemon_sec.md)
  * API 和 Socket 的訪問控制、Rootless 模式與授權外掛。

* [內核能力機制](18.4_kernel_capability.md)
  * 用 Linux Capabilities 精細控制容器權限。

* [其他安全特性](18.5_other_feature.md)
  * 系統呼叫過濾（Seccomp）與強制訪問控制（AppArmor / SELinux）。

* [鏡像安全](18.6_image_security.md)
  * 漏洞掃描、SBOM、簽名驗證，以及 CI/CD 整合。

## 安全掃描清單

部署前檢查：

| 檢查項 | 命令/方法 |
|--------|----------|
| 漏洞掃描 | 使用 `trivy image` 或 `docker scout cves` |
| 非 root 執行 | 檢查 Dockerfile 中的 `USER` 或 `--user` 參數 |
| 資源限制 | 檢查 `-m`、`--cpus` 和 `--pids-limit` 參數 |
| 唯讀檔案系統 | 檢查 `--read-only` |
| 無特權模式 | 確認沒有 `--privileged` |
| 最小能力 | 檢查 `--cap-drop ALL` 及新增的能力 |
| 禁止提權 | 檢查 `--security-opt no-new-privileges` |
| Docker Socket | 確認沒有掛載 `/var/run/docker.sock` |
| 網路隔離 | 檢查容器所在的網路和發布的連接埠，見 [9.6 網路隔離](../09_network/9.6_network_isolation.md) |
| 敏感資訊 | 確認鏡像和環境變數中沒有明文密碼 |
