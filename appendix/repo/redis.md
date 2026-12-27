## Redis

### 基本資訊

[Redis](https://en.wikipedia.org/wiki/Redis) 是記憶體鍵值資料庫。從 8.0 版起，使用者可以在 RSALv2、SSPLv1 和 AGPLv3 三種[許可證](https://redis.io/legal/licenses/)中任選其一。

該倉庫位於 [Docker Hub 的 Redis 官方鏡像頁](https://hub.docker.com/_/redis/)。具體可用版本以 Docker Hub 上的 tags 列表為準。

### 使用方法

資料庫監聽 `6379` 連接埠。

以下範例任選一種。[Redis 官方鏡像](https://hub.docker.com/_/redis)預設允許無密碼連線，因此前兩個範例只綁定宿主機迴環地址。

```bash
$ docker run --name some-redis -d -p 127.0.0.1:6379:6379 redis:8-alpine
```
需要[持久儲存](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)時，啟用 AOF，並把資料目錄 `/data` 掛載到命名卷：

```bash
$ docker run --name some-redis -d -p 127.0.0.1:6379:6379 \
    -v redis-data:/data \
    redis:8-alpine redis-server --appendonly yes
```
供其他容器連線時，無須對應連接埠。首先建立網路：
```bash
$ docker network create my-redis-net
```
然後啟動 Redis 容器：
```bash
$ docker run --name some-redis -d --network my-redis-net redis:8-alpine
```
最後啟動應用容器，應用以 `some-redis` 為主機名連線資料庫：
```bash
$ docker run --name some-app -d --network my-redis-net application-that-uses-redis
```
也可以用 `redis-cli` 連線：

```bash
$ docker run -it --rm \
    --network my-redis-net \
    redis:8-alpine \
    redis-cli -h some-redis
```

### Dockerfile

請到 [Redis 官方鏡像文件目錄](https://github.com/docker-library/docs/tree/master/redis) 查看。
