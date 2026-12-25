# 第七章 Dockerfile 指令詳解

## 什麼是 Dockerfile

Dockerfile 是一個文字檔案，其內包含了一條條的 **指令 (Instruction)**。其中，會修改檔案系統的指令（如 `RUN`、`COPY`、`ADD`）通常會建立新層，而只修改鏡像中繼資料的指令（如 `ENV`、`CMD`）不會新增檔案系統層。每一條指令的內容，都是在描述該鏡像應當如何建構。

在[第四章](../04_image/README.md)中，我們通過 `docker commit` 學習了鏡像的構成。但是，手動 `commit` 只能作為臨時修補，並不適合作為正式環境鏡像的建構方式。

使用 Dockerfile 建構鏡像有以下優勢：

*   **自動化**：可以通過 `docker build` 命令自動建構鏡像。
*   **可重複性**：建構步驟以文本形式保存，任何人都可以重複同樣的過程。若要每次得到相同的內容，還需固定基礎鏡像和軟體套件的版本。
*   **版本控制**：Dockerfile 可以納入版本控制系統（如 Git），便於追蹤變更。
*   **透明性**：任何人都可以通過閱讀 Dockerfile 瞭解鏡像的建構過程。

## 按層設計鏡像

Dockerfile 除了規定命令的執行順序，還決定哪些改動落在同一層。編寫時應注意三點：

- **合併相關命令**：`apt-get update` 與 `apt-get install` 寫在同一條 `RUN` 中，避免安裝時用到快取裡過期的軟體套件索引。
- **選擇合適的指令**：複製檔案時區分 `COPY` 與 `ADD`，啟動應用時區分 `CMD` 與 `ENTRYPOINT`。
- **控制鏡像大小**：快取和臨時檔案要在產生它們的那一層裡刪除，留到後面的層再刪，鏡像不會變小。

## Dockerfile 基本結構

Dockerfile 一般分為四部分：基礎鏡像資訊、中繼資料、鏡像操作指令和容器啟動時執行的指令。指定基礎鏡像的 `FROM` 已在 [4.5 節](../04_image/4.5_build.md)介紹。

註釋以 `#` 開頭，必須單獨成行。寫在指令後面的 `#` 會被當作參數，例如 `COPY . . # 複製原始碼` 會使建構失敗；`RUN`、`CMD` 和 `ENTRYPOINT` 的 shell 格式例外，行尾的 `#` 由 Shell 按註釋處理。

可執行 `docker buildx build --check` 校驗的[完整 Dockerfile 範例](https://github.com/doggy8088/docker_practice/blob/master/examples/validated/dockerfile/Dockerfile)與配套 `index.html` 保存在倉庫中。它使用 `scratch`，因此結構檢查不會解析遠端基礎鏡像中繼資料。下面的圍欄與該文件由測試強制保持一致。

<!-- canonical-example: dockerfile -->
```dockerfile
FROM scratch

COPY index.html /index.html
```

### 指令詳解

本章將詳細講解 Dockerfile 中的各個指令：

*   [RUN 執行命令](7.1_run.md)
*   [COPY 複製檔案](7.2_copy.md)
*   [ADD 更進階的複製檔案](7.3_add.md)
*   [CMD 容器啟動命令](7.4_cmd.md)
*   [ENTRYPOINT 入口點](7.5_entrypoint.md)
*   [ENV 設定環境變數](7.6_env.md)
*   [ARG 建構參數](7.7_arg.md)
*   [VOLUME 定義匿名卷](7.8_volume.md)
*   [EXPOSE 暴露連接埠](7.9_expose.md)
*   [WORKDIR 指定工作目錄](7.10_workdir.md)
*   [USER 指定當前使用者](7.11_user.md)
*   [HEALTHCHECK 健康檢查](7.12_healthcheck.md)
*   [ONBUILD 為他人作嫁衣裳](7.13_onbuild.md)
*   [LABEL 為鏡像新增中繼資料](7.14_label.md)
*   [SHELL 指令](7.15_shell.md)

### 進階特性

本章還將介紹 Dockerfile 的進階特性：

*   [多階段建構](7.17_multistage_builds.md)
*   [多階段建構實戰：Laravel 應用](7.18_multistage_builds_laravel.md)

### 參考與最佳做法

*   [參考文件](7.16_references.md)

## 使用 Dockerfile 建構鏡像

建構鏡像的基本命令格式為：

```bash
docker build [選項] <上下文路徑/URL/->
```
例如，在 Dockerfile 所在目錄執行：

```bash
docker build -t my-image:1.0 .
```

### 基礎鏡像的標記

- **本章範例**使用主版本或次版本標記，如 `ubuntu:24.04`、`node:24-alpine`、`nginx:1.30-alpine`。用 `docker build --pull` 重新建構時，會取得該版本系列的最新補丁。
- **不使用 `latest`，也不省略標記**（省略即為 `latest`）。它可能跨主版本變化，使建構突然失敗或行為改變。
- **正式環境**固定到具體版本並附上摘要，如 `nginx:1.30.9@sha256:<摘要>`，使每次建構使用同一個基礎鏡像。固定後不會自動獲得安全更新，需要定期修改版本並重新建構，可以藉助 Dependabot、Renovate 等工具。

部署服務鏡像時的標記選擇見[第五章](../05_container/README.md)。
