## PHP

### 基本資訊

[PHP](https://en.wikipedia.org/wiki/PHP)（PHP: Hypertext Preprocessor，超文本預處理器）是一種應用廣泛的開源通用指令碼語言，可嵌入到 HTML 中，尤其適合 Web 開發。

該倉庫位於 [Docker Hub 的 PHP 官方鏡像頁](https://hub.docker.com/_/php/)。具體可用版本以 Docker Hub 上的 tags 列表為準。

### 使用方法

下面的命令執行當前目錄中的一個 PHP 指令碼。

```bash
$ docker run -it --rm -v "$PWD":/app -w /app php:8.5-alpine php your-script.php
```

執行 Web 應用時，可以選用內建 Apache 的 `php:8.5-apache`，或者將 `php:8.5-fpm-alpine` 與 Nginx 搭配使用。

### Dockerfile

請到 [PHP 官方鏡像文件目錄](https://github.com/docker-library/docs/tree/master/php) 查看。
