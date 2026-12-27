## 本章小結

**Buildx 以 BuildKit 為引擎，在沿用 `docker build` 用法的同時，支援快取與密鑰掛載、批量建構、多架構鏡像和建構證明。**

| 概念 | 要點 |
|------|------|
| **BuildKit** | Docker 23.0 起 Linux 鏡像的預設建構引擎 |
| **快取掛載** | `RUN --mount=type=cache` 複用依賴下載快取，只能用於提高效能 |
| **Secret 掛載** | `RUN --mount=type=secret` 傳遞密鑰，不寫入鏡像層 |
| **buildx build** | `docker build` 是它的別名；建構結果是否載入到本地取決於 driver |
| **建構檢查** | `--check` 只檢查 Dockerfile 與建構參數，不執行建構 |
| **bake** | 從 HCL、JSON 或 Compose 檔案讀取目標，一次建構多個鏡像 |
| **建構證明** | 來源證明預設新增，SBOM 通過 `--sbom=true` 生成；經典鏡像儲存不支援 |
| **多架構建構** | `--platform` 指定多個目標架構 |
| **Manifest List** | 多架構鏡像的索引，每一項指向一個架構的鏡像 |

### 延伸閱讀

- [Dockerfile 指令詳解](../07_dockerfile/README.md)：Dockerfile 編寫基礎
- [多階段建構](../07_dockerfile/7.17_multistage_builds.md)：最佳化鏡像體積
- [Dockerfile 最佳做法](../appendix/best_practices.md)：編寫高效 Dockerfile
---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
