# 第十章 Docker Buildx

Docker Buildx 是一個 Docker CLI 外掛，使用 [Moby BuildKit](10.1_buildkit.md) 建構鏡像。它沿用 `docker build` 的用法，並增加了多平台建構、批量建構和建構證明等功能。

> Buildx 自 Docker 19.03 起可用，Docker 23.0 起 BuildKit 成為 Linux 鏡像的預設建構引擎。本章以 Docker Engine 29 為準。

## 本章內容

* [使用 BuildKit 建構鏡像](10.1_buildkit.md)
* [使用 Buildx 建構鏡像](10.2_buildx.md)
* [建構多種系統架構支援的 Docker 鏡像](10.3_multi-arch-images.md)

> **建構證明與鏡像儲存**：在支援建構證明（attestation）的環境中，BuildKit 預設為鏡像新增 `mode=min` 級別的來源證明（Provenance）；軟體物料清單（SBOM）需通過 `--sbom=true` 明確開啟。兩者都以 manifest 的形式附著在 **鏡像索引 (Image Index)** 上。
> Docker Engine 29 起**新安裝場景**預設啟用的 containerd image store 可以在本地保存鏡像索引，經典儲存後端（Classic Store）則不支援建構證明。鏡像推送到倉庫後，可用 `docker buildx imagetools inspect` 查看倉庫中的中繼資料，無需拉取完整鏡像。
