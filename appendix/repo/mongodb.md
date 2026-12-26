## MongoDB

### 基本資訊

[MongoDB](https://en.wikipedia.org/wiki/MongoDB) 是文件型 NoSQL 資料庫，社群版採用 [SSPL 許可證](https://www.mongodb.com/legal/licensing/community-edition)發布。

該倉庫位於 [Docker Hub 的 MongoDB 官方鏡像頁](https://hub.docker.com/_/mongo/)。具體可用版本以 Docker Hub 上的 tags 列表為準。

### 使用方法

資料庫監聽 `27017` 連接埠，資料保存在 `/data/db`。鏡像預設不啟用身份驗證，首次啟動時設定 `MONGO_INITDB_ROOT_USERNAME` 和 `MONGO_INITDB_ROOT_PASSWORD` 後，會建立管理員使用者並啟用驗證。

首先建立網路：
```bash
$ docker network create my-mongo-net
```
然後啟動 MongoDB 容器：
```bash
$ docker run --name some-mongo -d --network my-mongo-net \
    -v mongo-data:/data/db \
    -e MONGO_INITDB_ROOT_USERNAME=mongoadmin \
    -e MONGO_INITDB_ROOT_PASSWORD=mysecretpassword \
    mongo:8.0
```
最後啟動應用容器，應用以 `some-mongo` 為主機名連線資料庫：
```bash
$ docker run --name some-app -d --network my-mongo-net application-that-uses-mongo
```
也可以用 `mongosh` 連線（MongoDB 6.0 起已移除舊版 `mongo` 命令列工具）：

```bash
$ docker run -it --rm \
    --network my-mongo-net \
    mongo:8.0 \
    mongosh --host some-mongo --authenticationDatabase admin -u mongoadmin -p
```

### Dockerfile

請到 [MongoDB 官方鏡像文件目錄](https://github.com/docker-library/docs/tree/master/mongo) 查看。
