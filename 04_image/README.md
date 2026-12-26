# 第四章 使用鏡像

鏡像是 Docker 的三大基本概念之一。

執行容器前，本地必須有對應的鏡像；如果沒有，Docker 會先從鏡像倉庫下載。

## 本章內容

* [從倉庫獲取鏡像](4.1_pull.md)
* [列出鏡像](4.2_list.md)
* [刪除本地鏡像](4.3_rm.md)
* [利用 commit 理解鏡像構成](4.4_commit.md)
* [使用 Dockerfile 客製化鏡像](4.5_build.md)
* [其他製作鏡像的方式](4.6_other.md)
* [鏡像的實作原理](4.7_internal.md)

> **版本說明：鏡像儲存**
>
> Docker Engine 29 起，**全新安裝**預設使用 **containerd 鏡像儲存**（containerd image store）；從舊版本升級的環境繼續使用傳統鏡像儲存，直到手動切換。containerd 鏡像儲存可以在本地保存多平台鏡像，以及建構時附帶的來源證明（provenance）和軟體物料清單（SBOM）。鏡像 ID 的含義和佔用空間的計算方式也隨之改變，見 [4.2 列出鏡像](4.2_list.md)。本章的範例輸出均以 containerd 鏡像儲存為準。
