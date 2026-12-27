## Nginx

### 基本資訊

[Nginx](https://en.wikipedia.org/wiki/Nginx) 是開源的高效能 Web 伺服器，也可用作反向代理、負載平衡器，以及 SMTP、POP3、IMAP 郵件代理。

該倉庫位於 [Docker Hub 的 Nginx 官方鏡像頁](https://hub.docker.com/_/nginx/)。具體可用版本以 Docker Hub 上的 tags 列表為準。

### 使用方法

下面的命令啟動一個靜態頁面伺服器，並把容器的 `80` 連接埠對應到本地的 `8080` 連接埠。

```bash
$ docker run --name some-nginx -d -p 8080:80 \
    -v /some/content:/usr/share/nginx/html:ro \
    nginx:1.30-alpine
```
也可以不掛載目錄，而是用 Dockerfile 把靜態頁面複製到鏡像中：

```docker
FROM nginx:1.30-alpine
COPY static-html-directory /usr/share/nginx/html
```
然後建構鏡像並啟動容器。

```bash
$ docker build -t some-content-nginx:1.0 .
$ docker run --name some-content -d -p 8081:80 some-content-nginx:1.0
```
Nginx 的預設組態檔路徑為 `/etc/nginx/nginx.conf`，可以掛載本地的組態檔來替換它：

```bash
$ docker run --name some-nginx-conf -d -p 8082:80 \
    -v /path/nginx.conf:/etc/nginx/nginx.conf:ro \
    nginx:1.30-alpine
```

### Dockerfile

請到 [Nginx 官方鏡像文件目錄](https://github.com/docker-library/docs/tree/master/nginx) 查看。
