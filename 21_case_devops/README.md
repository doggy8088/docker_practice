# 第二十一章 實戰案例 - DevOps

DevOps 強調開發與運維協作，把建構、測試和部署交給自動化流程完成。持續整合與持續部署 (CI/CD) 流水線負責執行這些步驟，Docker 鏡像是在其中傳遞的交付物：測試環境驗證過的鏡像，就是最後部署到正式環境的鏡像。

本章先用 GitLab CI 說明從提交程式碼到部署的流程，再介紹 GitHub Actions 和 Drone 的組態方法，接著講如何在 IDE 中使用容器化的開發環境，最後給出 Go、Rust、資料庫和微服務的完整範例。

## 版本說明

- GitHub Actions 範例使用主版本標記（如 `actions/checkout@v7`），生產流水線應固定到完整 commit SHA，理由見 21.2.3 節。
- 語言鏡像和基礎鏡像使用次版本標記（如 `golang:1.27-alpine`、`rust:1.100-alpine`、`alpine:3.24`），資料庫鏡像使用主版本標記（如 `postgres:18-alpine`、`redis:8-alpine`）。
- 正式環境應固定到具體版本和摘要 (digest)，並定期更新以獲得安全修復。

## 章節內容導覽

* [DevOps 完整工作流](21.1_devops_workflow.md) — 用 GitLab CI 測試、建構和部署
* [GitHub Actions](21.2_github_actions.md) — 建構鏡像並推送到 Registry
* [Drone](21.3_drone.md) — 部署 Drone 並執行第一條流水線
* [Drone Demo](21.4_drone_demo.md) — 配套範例文件的用法
* [在 IDE 中使用 Docker](21.5_ide.md) — 用 Compose 執行開發容器
* [VS Code](21.6_vsCode.md) — 組態 Dev Containers
* [實戰案例](21.7_practical_examples.md) — Go、Rust、資料庫與微服務的 Dockerfile 和 Compose 文件
* [本章小結](summary.md)
