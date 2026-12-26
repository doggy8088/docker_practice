# 第一章 Docker 簡介

本章從一個小型 Web 應用入手，介紹 Docker 是什麼、能解決哪些問題，以及它與虛擬機器的區別。

> **版本提示**：本書內容及範例基於 **Docker Engine v29.x** 及以上版本。自 v29 起，全新安裝的 Docker Engine 預設使用 `containerd` 鏡像儲存（containerd image store），取代傳統鏡像儲存中的 graph driver；從舊版本升級的環境繼續使用原有儲存，需要手動切換。新的儲存可以在本地保存多架構鏡像，以及軟體物料清單（SBOM）、建構來源（provenance）等證明資訊。

## 本章內容

* [快速上手](1.1_quickstart.md)：建構一個鏡像並執行容器。
* [什麼是 Docker](1.2_what.md)：說明 Docker 與虛擬機器的區別、所依賴的內核技術（Namespace、Cgroups、Union FS）和發展歷史。
* [為什麼要用 Docker](1.3_why.md)：從環境一致性、啟動速度、資源佔用、交付和遷移等方面說明 Docker 的優勢，以及不適合使用的場景。

## 學習目標

學完本章後，你應能：

1. 說明 Docker 的基本原理，以及容器與虛擬機器的區別。
2. 判斷 Docker 能解決哪些開發和運維問題，哪些場景不宜使用。
3. 建構鏡像，並用它執行一個簡單的應用。
