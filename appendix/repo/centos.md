## CentOS

### 基本資訊

[CentOS](https://en.wikipedia.org/wiki/CentOS) 曾是流行的 Linux 發行版，由 Red Hat Enterprise Linux（RHEL）的原始碼重新建構而成。

> ⚠️ **重要提示**：CentOS 8 已於 2021 年 12 月 31 日停止維護（EOL），CentOS 7 已於 2024 年 6 月 30 日停止維護。Docker Hub 上的 CentOS 官方鏡像不再更新，已知的安全漏洞也不會修復。
>
> 新項目應改用以下發行版：
> - [Rocky Linux](https://hub.docker.com/r/rockylinux/rockylinux)：CentOS 創始人之一發起的社群項目，與 RHEL 相容。
> - [AlmaLinux](https://hub.docker.com/_/almalinux)：由 AlmaLinux OS 基金會管理、CloudLinux 等公司贊助的發行版，與 RHEL 相容。
> - [CentOS Stream](https://quay.io/repository/centos/centos)：RHEL 的上游開發分支，鏡像發布在 Quay.io，適合提前測試與下一個 RHEL 次版本的相容性，不建議用於正式環境。

舊鏡像仍保留在 [Docker Hub 的 CentOS 官方鏡像頁](https://hub.docker.com/_/centos)，包含 CentOS 5～8 各版本，僅作歷史歸檔。

### 使用方法

Rocky Linux 和 AlmaLinux 都在維護 8、9、10 三個主版本。以 Rocky Linux 9 為例：

```bash
$ docker run --name rocky -it rockylinux/rockylinux:9 bash
```
如果必須維護依賴 CentOS 7 的舊項目，仍可啟動舊鏡像：

```bash
$ docker run --name centos -it centos:7 bash
```

### Dockerfile

請到 [CentOS 官方鏡像頁](https://hub.docker.com/_/centos) 查看。
