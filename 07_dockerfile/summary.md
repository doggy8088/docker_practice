## 本章小結

**Dockerfile 的每條指令都要考慮兩件事：它改變了哪一層，以及它在建構時還是執行時期生效。** 前者決定鏡像大小和快取能否複用，後者決定變數、連接埠和啟動命令的行為。各指令的要點如下，其中 `FROM` 在 [4.5 節](../04_image/4.5_build.md)介紹。

| 指令 | 作用 | 關鍵要點 |
|------|------|---------|
| **FROM** | 指定基礎鏡像 | 必須是第一條建構指令；只有全域 `ARG` 能寫在它之前 |
| **RUN** | 在新層執行命令 | 相關命令寫在同一條中，並在同一層清理快取；管道啟用 `pipefail` |
| **COPY** | 複製檔案 | 普通複製優先使用；`--from` 可從其他階段或鏡像複製 |
| **ADD** | 更進階的複製 | 自動解壓本地 tar；下載 URL 時用 `--checksum` 校驗 |
| **CMD** | 預設命令或參數 | 使用 exec 格式；會被 `docker run` 的參數替換 |
| **ENTRYPOINT** | 容器入口點 | 固定啟動程式，CMD 作為預設參數；入口指令碼用 `exec` 啟動應用 |
| **ENV** | 設定環境變數 | 建構時 + 執行時期均生效 |
| **ARG** | 建構參數 | 僅建構時生效，FROM 後需重新宣告 |
| **VOLUME** | 定義匿名卷 | 先寫入初始文件再宣告；空卷會複製鏡像內容，繫結掛載會遮住它 |
| **EXPOSE** | 宣告連接埠 | 僅文件作用，不自動對應 |
| **WORKDIR** | 指定工作目錄 | 替代 `RUN cd`，目錄不存在會自動建立 |
| **USER** | 指定執行使用者 | 使用者名必須已存在；在指令碼中切換使用者時用 `setpriv` 或 `gosu` |
| **HEALTHCHECK** | 健康檢查 | Docker 只標記狀態，不會重啟不健康的容器 |
| **ONBUILD** | 延遲執行指令 | 只繼承一次，不可級聯 |
| **LABEL** | 新增中繼資料 | 推薦 OCI 標準標記，替代 MAINTAINER |
| **SHELL** | 更改預設 shell | 只影響 shell 格式的指令；所選 shell 必須在鏡像中 |

[多階段建構](7.17_multistage_builds.md)把編譯環境和執行環境分開，最終鏡像只包含執行所需的文件；[Laravel 實戰](7.18_multistage_builds_laravel.md)用四個階段建構了應用和 nginx 兩個鏡像。

### 生產鏡像快速檢查清單

發布生產鏡像之前，逐條檢查：

- [ ] 基礎鏡像固定到具體版本和摘要，並有定期更新的安排
- [ ] 使用了多階段建構，最終鏡像不含編譯工具鏈
- [ ] 以非 root 使用者執行（`USER` 指令）
- [ ] `COPY` 優先於 `ADD`，且僅複製必要文件
- [ ] `apt-get update`、`apt-get install` 和清理索引寫在同一條 `RUN` 中
- [ ] 密碼、token 沒有出現在 `ENV`、`ARG` 和複製的文件中
- [ ] 設定了 `HEALTHCHECK`（部署到 Kubernetes 時改用探針）
- [ ] 使用了 `.dockerignore` 排除 `.git`、`node_modules` 等無關文件
- [ ] 建構出的鏡像使用具體版本號或 commit hash 作為標記，而非 `latest`

> 更完整的編寫指南見[附錄：Dockerfile 最佳做法](../appendix/best_practices.md)。

### 延伸閱讀

- [使用 Dockerfile 客製化鏡像](../04_image/4.5_build.md)：Dockerfile 入門
- [多階段建構](7.17_multistage_builds.md)：最佳化鏡像大小
- [Dockerfile 最佳做法](../appendix/best_practices.md)：編寫指南
- [安全](../18_security/README.md)：容器安全實踐
- [Compose 範本檔案](../11_compose/11.5_compose_file.md)：Compose 中的組態

---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
