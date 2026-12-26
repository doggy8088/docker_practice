# 第十一章 Docker Compose

Docker Compose 用一個 YAML 檔案定義多容器應用，並在單個 Docker 主機上執行它。跨主機叢集編排應使用 Swarm、Kubernetes 或雲廠商託管服務。

> ⚠️ **Compose V1 已停止支援**
>
> 用 Python 編寫的 Compose V1（命令為 `docker-compose`）已於 2023 年中停止支援。現行版本用 Go 編寫，是 Docker CLI 的官方外掛，命令為 `docker compose`（中間為空格）。本書使用 Compose v5，它與 v2 功能一致。

## Docker Compose 解決什麼問題？

假設一個 Web 應用由前端、後端、資料庫三個容器組成，啟動它們需要處理：

1. **啟動順序**：先啟動資料庫，再啟動後端，最後啟動前端
2. **網路連線**：三個容器需要能彼此通信
3. **卷掛載**：本地程式碼需要掛載到容器內
4. **環境變數**：每個服務的組態需要逐個設定

用 `docker run` 逐個啟動，就要維護三條冗長的命令。**Compose 把這些組態記錄在一個 YAML 檔案中**，團隊成員執行 `docker compose up` 即可得到相同的開發或測試環境。

本章先介紹安裝、基本用法、命令和範本檔案，再以四個 Web 應用為例說明具體組態。

* [簡介](11.1_introduction.md)
* [安裝與卸載](11.2_install.md)
* [使用](11.3_usage.md)
* [命令說明](11.4_commands.md)
* [Compose 範本檔案](11.5_compose_file.md)
* [實戰 Django](11.6_django.md)
* [實戰 Rails](11.7_rails.md)
* [實戰 WordPress](11.8_wordpress.md)
* [實戰 LNMP](11.9_lnmp.md)
