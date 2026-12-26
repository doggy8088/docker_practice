## MySQL

### 基本資訊

[MySQL](https://en.wikipedia.org/wiki/MySQL) 是開源的關係資料庫。

該倉庫位於 [Docker Hub 的 MySQL 官方鏡像頁](https://hub.docker.com/_/mysql/)。具體可用版本以 Docker Hub 上的 tags 列表為準。`latest` 指向創新版（Innovation），需要長期維護時應選擇 `8.4` 等 LTS 版本。

### 使用方法

首次啟動時必須通過環境變數指定 root 密碼的設定方式，否則容器會報錯退出。常用的環境變數包括：

* `MYSQL_ROOT_PASSWORD`：root 使用者的密碼；也可以改用 `MYSQL_RANDOM_ROOT_PASSWORD=yes` 隨機生成密碼並寫入容器記錄
* `MYSQL_DATABASE`：首次啟動時建立的資料庫
* `MYSQL_USER`、`MYSQL_PASSWORD`：首次啟動時建立的普通使用者及其密碼，該使用者擁有上述資料庫的全部權限

資料庫監聽 `3306` 連接埠，資料保存在 `/var/lib/mysql`。首先建立網路：
```bash
$ docker network create my-mysql-net
```
然後啟動 MySQL 容器，並用命名卷儲存資料：
```bash
$ docker run --name some-mysql -d --network my-mysql-net -v mysql-data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=mysecretpassword mysql:8.4
```
最後啟動應用容器，應用以 `some-mysql` 為主機名連線資料庫：
```bash
$ docker run --name some-app -d --network my-mysql-net application-that-uses-mysql
```
也可以用 `mysql` 命令列客戶端連線：

```bash
$ docker run -it --rm \
    --network my-mysql-net \
    mysql:8.4 \
    mysql -hsome-mysql -uroot -p
```

### Dockerfile

請到 [MySQL 官方鏡像文件目錄](https://github.com/docker-library/docs/tree/master/mysql) 查看。
