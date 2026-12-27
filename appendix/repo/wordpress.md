## WordPress

### 基本資訊

[WordPress](https://en.wikipedia.org/wiki/WordPress) 是開源的部落格和內容管理系統，基於 PHP 和 MySQL。

該倉庫位於 [Docker Hub 的 WordPress 官方鏡像頁](https://hub.docker.com/_/wordpress/)。具體可用版本以 Docker Hub 上的 tags 列表為準。

### 使用方法

WordPress 需要連線 MySQL 資料庫，容器內的 Web 服務監聽 `80` 連接埠。

首先建立網路：
```bash
$ docker network create my-wordpress-net
```
啟動 MySQL 容器，同時建立 WordPress 使用的資料庫和使用者：
```bash
$ docker run --name some-mysql -d --network my-wordpress-net \
    -v wordpress-db:/var/lib/mysql \
    -e MYSQL_RANDOM_ROOT_PASSWORD=yes \
    -e MYSQL_DATABASE=wordpress \
    -e MYSQL_USER=wordpress \
    -e MYSQL_PASSWORD=mysecretpassword \
    mysql:8.4
```
啟動 WordPress 容器，資料庫名、使用者名和密碼必須與上面一致：
```bash
$ docker run --name some-wordpress -d --network my-wordpress-net \
    -p 8080:80 \
    -v wordpress-data:/var/www/html \
    -e WORDPRESS_DB_HOST=some-mysql \
    -e WORDPRESS_DB_USER=wordpress \
    -e WORDPRESS_DB_PASSWORD=mysecretpassword \
    -e WORDPRESS_DB_NAME=wordpress \
    wordpress:7
```
待 MySQL 初始化完成後，訪問 `http://localhost:8080` 進入安裝頁面。

範例中的環境變數含義如下：

* `WORDPRESS_DB_HOST`：MySQL 服務的主機名
* `WORDPRESS_DB_USER`：MySQL 資料庫的使用者名
* `WORDPRESS_DB_PASSWORD`：MySQL 資料庫的密碼
* `WORDPRESS_DB_NAME`：WordPress 要使用的資料庫名，該資料庫必須已經存在，WordPress 容器不會建立它

使用 Compose 部署的方法見[實戰 WordPress](../../11_compose/11.8_wordpress.md)。

### Dockerfile

請到 [WordPress 官方鏡像文件目錄](https://github.com/docker-library/docs/tree/master/wordpress) 查看。
