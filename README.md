# Docker 從入門到實踐

從容器入門，用 Compose 部署多服務應用，再學 Kubernetes 編排。

**[線上閱讀](https://baohua.ai/books/docker_practice/)** · [English edition](https://baohua.ai/books/docker_practice/en/) · [GitBook 閱讀](https://yeasy.gitbook.io/docker_practice) · [全書目錄](https://github.com/doggy8088/docker_practice/blob/master/SUMMARY.md) · [中文 PDF 預覽版](https://github.com/doggy8088/docker_practice/releases/download/preview-pdf/docker_practice.pdf) · [英文 PDF 預覽版](https://github.com/doggy8088/docker_practice/releases/download/preview-pdf/docker_practice-en.pdf) · [進階閱讀](#jin-jie-yue-du)

## 從哪裡開始

- **[第一次用 Docker](01_introduction/1.1_quickstart.md)** · 安裝 Docker，建構鏡像並執行第一個容器。
- **[想部署多服務應用](11_compose/11.3_usage.md)** · 用 Compose 同時啟動 Flask 和 Redis。
- **[想學容器編排](13_kubernetes_concepts/13.5_practice.md)** · 用 kind 搭建叢集，部署 Nginx 並觀察滾動更新。

按階段學習、練習與自測，見[附錄八 · Docker 學習路線圖與知識體系](https://yeasy.gitbook.io/docker_practice/fu-lu/appendix/learning_roadmap)。

## 關於本書

本書適合具備基礎 Linux 知識的初學者，也可作為容器開發和運維的參考。書中範例以 [Docker Engine v29.x](https://docs.docker.com/engine/release-notes/29/) 為基礎。

<img src="_images/open-source-cover.jpg" width="150" alt="《Docker 從入門到實踐》開源版封面">

<a name="zheng-shi-chu-ban"></a>
<a name="jin-jie-yue-du"></a>

## 進階閱讀

**《Docker 技術入門與實戰》第 4 版**

正式出版，部分主題有更深入的講解。

[京東圖書](https://item.jd.com/15245456.html) · [豆瓣電子書](https://read.douban.com/ebook/685863553/) · [機械工業出版社](https://ebooks.cmpbook.com/detail?id=28975)

<img src="_images/docker_primer4.jpg" width="165" alt="《Docker 技術入門與實戰》第 4 版封面">

<details>

<summary>按角色選讀</summary>

| 讀者角色 | 學習重點 | 核心成果 |
|---------|---------|---------|
| **運維新手** | 第 1-6 章 | 掌握容器的基本概念與操作 |
| **開發者** | 第 1-8 章 → 第 11 章 | 學會容器化應用的建構與部署 |
| **DevOps 工程師** | 第 1-11 章 → 第 13-14 章 → 第 18-21 章 | 實作容器編排與自動化部署流程 |
| **架構師** | 第 1-6 章 → 第 12-17 章 → 第 18-19 章 | 設計高可用、高效能的容器基礎設施 |

</details>

## 全書結構

- **入門篇（第 1–6 章）** · 從[第一章](https://yeasy.gitbook.io/docker_practice/di-yi-bu-fen-ru-men-pian/01_introduction)開始，學習鏡像、容器和倉庫的概念與操作。
- **進階篇（第 7–11 章）** · 從[第七章 Dockerfile 指令詳解](https://yeasy.gitbook.io/docker_practice/di-er-bu-fen-jin-jie-pian/07_dockerfile)開始，學習鏡像客製化、資料與網路管理、Buildx 和 Compose。
- **深入篇（第 12–17 章）** · 從[底層實作](https://yeasy.gitbook.io/docker_practice/di-san-bu-fen-shen-ru-pian/12_implementation)開始，瞭解 Kubernetes、etcd、容器雲端服務和 Podman 等生態項目。
- **實戰篇（第 18–21 章）** · 從[容器安全](https://yeasy.gitbook.io/docker_practice/di-si-bu-fen-shi-zhan-pian/18_security)開始，學習安全防護、監控與記錄，以及作業系統和 CI/CD 案例。

## 延伸閱讀

- [《前線部署工程實踐指南》](https://baohua.ai/books/forward_deployed_engineering_guide/) · 將容器、Kubernetes、GitOps、IaC、供應鏈、安全、觀測與 SLO 組合成可交付、可審計、可運營的部署工程體系。

<details>

<summary>更多系列圖書</summary>

- [《智慧體 Harness 工程指南》](https://baohua.ai/books/harness_engineering_guide/) · Agent 基礎設施中的容器化部署與隔離。
- [《大模型安全權威指南》](https://baohua.ai/books/ai_security_guide/) · 容器安全與 AI 系統安全的交叉實踐。
- [《區塊鏈技術指南》](https://baohua.ai/books/blockchain_guide/) · 區塊鏈節點的容器化部署。

</details>

## 回饋與貢獻

歡迎在 [GitHub Issues](https://github.com/doggy8088/docker_practice/issues/new/choose) 報告勘誤或提出建議，也歡迎[參與項目維護](CONTRIBUTING.md)。

[修訂記錄](CHANGELOG.md) · [貢獻者名單](https://github.com/doggy8088/docker_practice/graphs/contributors)

<details>

<summary>本地閱讀與 PDF 預覽版</summary>

在倉庫根目錄執行以下命令，打開 [本地預覽](http://127.0.0.1:9000/) 即可閱讀。修改並儲存文件後，頁面會自動重新整理。

```bash
docker compose up -d --wait
```

預設從 [GitHub 容器倉庫](https://github.com/yeasy/mdpress/pkgs/container/mdpress) 拉取最新穩定版 mdPress 鏡像（`ghcr.io/yeasy/mdpress:latest`）。鏡像已快取時，可用 `docker compose up -d --wait --pull never` 離線啟動。閱讀結束後執行 `docker compose down`。

在 macOS 上，也可以用 Homebrew 安裝 mdPress。安裝後的命令名為 `mdpress-cli`，預覽地址相同。

```bash
brew install --cask yeasy/tap/mdpress-cli
mdpress-cli serve
```

中英文 PDF 預覽版隨主分支更新。[正式版下載](https://github.com/doggy8088/docker_practice/releases/latest/download/docker_practice-zh-tw.pdf)。

</details>

<details>

<summary>支援項目</summary>

如果本書對你有幫助，歡迎掃碼支援項目。

<p align="center">
<img width="200" src="_images/donate.jpeg" alt="項目讚賞二維碼">
</p>

</details>

<details>

<summary>Star History</summary>

<p align="center">
  <a href="https://star-history.com/#doggy8088/docker_practice&Date">
    <img src="https://api.star-history.com/svg?repos=doggy8088/docker_practice&type=Date" alt="Star History Chart">
  </a>
</p>

</details>

## 許可證

本書採用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 許可證。

在註明作者、不用於商業目的的前提下，你可以分享和改編本書內容；改編作品須採用相同的許可證發布。
