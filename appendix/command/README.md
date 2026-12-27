# 附錄三：Docker 命令查詢

## 基本語法

Docker 命令分為客戶端命令和伺服器端命令兩類。前者是日常使用的操作介面，後者用來啟動 Docker 守護行程。

* 客戶端命令：基本格式為 `docker [OPTIONS] COMMAND [arg...]`；

* 伺服器端命令：基本格式為 `dockerd [OPTIONS]`。

可以通過 `docker --help` 和 `dockerd --help` 查看本機版本支援的命令和選項。

接下來的兩節分別介紹這兩個命令。
