## MinIO

[MinIO](https://github.com/minio/minio) 是相容 Amazon S3 介面的物件儲存服務，適合存放圖片、影片、記錄、備份等非結構化資料。社群版採用 AGPLv3 許可證。

> ⚠️ **社群版已停止維護**：MinIO 從 2025 年 10 月起只以原始碼形式分發社群版，不再提供預編譯程式和新鏡像；程式碼倉庫也已歸檔，[專案說明](https://github.com/minio/minio#readme)寫明不再維護。Docker Hub 上的 `minio/minio` 倉庫已無法訪問，舊教學課程中的 `docker run minio/minio` 會拉取失敗。

### 如何選擇

* **已有 MinIO 部署**：內網保存的舊鏡像仍能執行，但不會再收到安全更新，應限制訪問範圍並安排遷移。
* **繼續使用 MinIO 公司的產品**：官方現在提供採用商業許可證的 AIStor，其中 [AIStor Free](https://www.min.io/pricing) 可免費單節點部署，啟動時需要許可證文件，步驟見 [AIStor 容器安裝文件](https://docs.min.io/aistor/installation/container/install/)。
* **需要開源軟體**：可評估 [RustFS](https://github.com/rustfs/rustfs)（Apache 2.0）、[SeaweedFS](https://github.com/seaweedfs/seaweedfs)（Apache 2.0）或 [Garage](https://garagehq.deuxfleurs.fr/)（AGPLv3）。它們對 S3 介面的支援範圍不同，遷移前應使用自己的客戶端和資料測試。

### 使用 RustFS 搭建 S3 相容儲存

下面的命令在本機啟動單節點 RustFS，適合開發和測試。請先替換訪問密鑰和私有密鑰；如果不設定，RustFS 會使用公開的預設值 `rustfsadmin`。

```bash
$ docker run -d --name rustfs \
    -p 127.0.0.1:9000:9000 -p 127.0.0.1:9001:9001 \
    -e RUSTFS_ACCESS_KEY=改成自己的訪問密鑰 \
    -e RUSTFS_SECRET_KEY=改成自己的私有密鑰 \
    -v rustfs-data:/data \
    rustfs/rustfs:1.1.0
```
S3 介面地址為 `http://localhost:9000`，Web 主控台地址為 `http://localhost:9001`，使用上面設定的密鑰登錄。

容器以 UID 10001 執行。如果把命名卷換成宿主機目錄，需要先執行 `sudo chown -R 10001:10001 <目錄>`，否則服務無法寫入資料。

### 離線部署

目標伺服器不能訪問公網時，先在聯網的伺服器上拉取並匯出鏡像：

```bash
$ docker pull rustfs/rustfs:1.1.0
$ docker save -o rustfs-1.1.0.tar rustfs/rustfs:1.1.0
```
兩台伺服器的 CPU 架構應當一致。匯出時使用鏡像名和標記，不要使用鏡像 ID，否則匯入後鏡像沒有名稱。

把檔案複製到目標伺服器後匯入，再執行上一節的啟動命令：

```bash
$ docker load -i rustfs-1.1.0.tar
```
