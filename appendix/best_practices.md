## 附錄四：Dockerfile 最佳做法

本附錄根據 Docker 官方文件 [Building best practices](https://docs.docker.com/build/building/best-practices/) 整理，並補充了本書的說明。

### 一般性的指南和建議

#### 容器應該是短暫的

從鏡像啟動的容器應當可以隨時停止、銷燬，再用極少的設定和組態建立新容器替換。因此，需要保留的資料應存放在資料卷或外部服務中，不要留在容器的可寫層裡。

#### 使用 `.dockerignore` 檔案

在建構上下文的根目錄下建立 `.dockerignore` 檔案，排除 `.git`、`node_modules`、本地密鑰等與建構無關的文件，可以加快建構，也能避免把敏感檔案複製到鏡像中。它的語法與 Git 的 `.gitignore` 文件相似。

#### 使用多階段建構

[多階段建構](../07_dockerfile/7.17_multistage_builds.md)把編譯環境和執行環境分開，最終鏡像只包含執行應用所需的文件。互不依賴的階段還可以並行建構。需要快取依賴或使用憑據時，可以配合 BuildKit 的[快取掛載和 secret 掛載](../10_buildx/10.1_buildkit.md)。

#### 避免安裝不必要的包

不必要的包會增加依賴、鏡像體積和建構時間，也會擴大攻擊面。例如，資料庫鏡像中不需要文字編輯器。

#### 一個容器只負責一項服務

將不同的服務放到不同的容器中，便於單獨擴充、升級和複用。例如，一個 Web 應用可以拆分為 Web 服務、資料庫和快取三個容器，並通過 [Docker 自訂網路](../09_network/9.3_custom_network.md)互相訪問。

每個容器只執行一個行程是常用的經驗做法，但不是硬性規定。有些程式本身就會建立多個工作行程，例如 Apache。

#### 合理控制鏡像層數

檔案系統層主要由 `RUN`、`COPY` 和 `ADD` 指令產生。應把相關的命令合併到同一條 `RUN` 指令中，並在其中清理臨時檔案，因為後面的層無法減小前面的層。使用多階段建構時，不必為了減少層數而犧牲建構階段的可讀性。

#### 將多行參數排序

安裝多個包時，將它們分行書寫並按字母順序排列，可以避免重複，也便於修改和審查。建議在反斜槓 `\` 之前新增一個空格，以增加可讀性。

下面是來自 `buildpack-deps` 鏡像的例子：

```docker
RUN apt-get update && apt-get install -y --no-install-recommends \
  bzr \
  cvs \
  git \
  mercurial \
  subversion \
  && rm -rf /var/lib/apt/lists/*
```

#### 建構快取

建構鏡像時，Docker 依次檢查 `Dockerfile` 中的每條指令能否使用已有的快取。匹配規則如下：

* 指令與快取中對應層的指令完全一致，並且它依賴的前面各層都命中快取時，才能使用快取。
* 對於 `ADD`、`COPY` 以及使用繫結掛載的 `RUN --mount=type=bind` 指令，還會根據涉及文件的內容和中繼資料計算校驗和，校驗和變化則快取失效。文件的修改時間（`mtime`）不計入校驗和。
* 對於其他 `RUN` 指令，只比較指令字串，不檢查命令會產生什麼結果。例如，即使軟體源已經更新，`RUN apt-get -y update` 仍會命中快取。

一旦某條指令的快取失效，它之後的所有指令都會重新執行。因此，應把不常變化的指令放在前面，把經常變化的指令放在後面。

`docker build --no-cache` 會忽略快取，重新執行全部指令，但不會更新本地已有的基礎鏡像；需要同時檢查基礎鏡像的更新時，加上 `--pull` 選項。建議定期用這兩個選項重新建構鏡像，以獲得安全更新。

### Dockerfile 指令

下面針對 `Dockerfile` 中各種指令的最佳編寫方式給出建議。

#### FROM

儘可能選擇 [Docker 官方鏡像](https://hub.docker.com/search?badges=official)或經過認證的發行方提供的鏡像，並在滿足需求的前提下選擇較小的鏡像。[Alpine](https://hub.docker.com/_/alpine/) 鏡像的壓縮體積只有幾 MB，但它使用 musl libc，依賴 glibc 的程式可能無法執行，這時可以選擇各鏡像的 `slim` 版本。

標記指向的內容會隨發行方更新而變化。生產鏡像應固定基礎鏡像的具體版本和摘要，例如 `FROM alpine:3.24.2@sha256:<摘要>`，並在有更新時及時修改。

#### LABEL

鏡像標記（Label）可以用來組織鏡像、記錄許可資訊、輔助自動化建構等。`LABEL` 指令後面是一個或多個鍵值對，常見寫法如下。

> 注意：值中包含空格時，必須用引號括起來或對空格轉義；值本身包含引號時，必須對引號轉義。

```docker
# 每條指令設定一個標記

LABEL com.example.version="0.0.1-beta"

LABEL vendor="ACME Incorporated"

LABEL com.example.release-date="2015-02-12"

LABEL com.example.version.is-production=""
```
也可以在一條 `LABEL` 指令中設定多個標記。Docker 1.10 之前的版本會為每條 `LABEL` 指令增加一層，需要用這種寫法減少層數；現在兩種寫法的效果相同，可以按可讀性選擇。

```docker
# 用續行符將多個標記寫在一條指令中

LABEL vendor=ACME\ Incorporated \
      com.example.is-beta= \
      com.example.is-production="" \
      com.example.version="0.0.1-beta" \
      com.example.release-date="2015-02-12"
```
關於標記可以接受的鍵值對，參考 [Label keys and values](https://docs.docker.com/engine/manage-resources/labels/#label-keys-and-values)。關於查詢標記資訊，參考 [Manage labels on objects](https://docs.docker.com/engine/manage-resources/labels/#manage-labels-on-objects)。

#### RUN

較長或較複雜的 `RUN` 指令應當用反斜槓 `\` 分成多行，以便閱讀和維護。

##### apt-get

在基於 Debian 或 Ubuntu 的鏡像中，`RUN` 指令常用來通過 `apt-get` 安裝軟體套件，需要注意以下幾點。

需要更新基礎鏡像中的軟體套件時，優先使用 `docker build --pull` 獲取新的基礎鏡像，而不是執行 `RUN apt-get upgrade`。後者會在鏡像中同時保留新舊兩份文件，使用快取時也不會重新執行。如果只需要升級個別軟體套件，用 `apt-get install -y` 指定它即可。

始終將 `apt-get update` 和 `apt-get install` 寫在同一條 `RUN` 指令中，例如：

```docker
RUN apt-get update && apt-get install -y --no-install-recommends \
    package-bar \
    package-baz \
    package-foo
```
如果將 `apt-get update` 放在單獨的 `RUN` 指令中，快取會帶來問題。假設有以下 `Dockerfile`：

```docker
FROM ubuntu:24.04

RUN apt-get update

RUN apt-get install -y curl
```
建構後，所有的層都保存在快取中。後來在 `apt-get install` 中新增了一個包：

```docker
FROM ubuntu:24.04

RUN apt-get update

RUN apt-get install -y curl nginx
```
`RUN apt-get update` 指令沒有變化，因此 Docker 直接使用快取，不會重新執行。後面的 `apt-get install` 只能依據舊的軟體套件索引，可能安裝過時的版本，也可能因為軟體源中已經沒有舊版本而失敗。

將兩條命令寫在一起後，只要修改了軟體套件列表，就會同時更新索引並重新安裝，這種做法稱為快取破壞（cache busting）。修改固定的版本號也有同樣的效果，例如：

```docker
RUN apt-get update && apt-get install -y --no-install-recommends \
    package-bar \
    package-baz \
    package-foo=1.3.*
```
固定版本還可以避免軟體套件意外升級導致的問題。

下面的 `RUN` 指令以 `ubuntu:24.04` 為基礎鏡像，綜合了以上建議：

```docker
RUN apt-get update && apt-get install -y --no-install-recommends \
    automake \
    build-essential \
    ca-certificates \
    curl \
    git \
    libcap-dev \
    libsqlite3-dev \
    s3cmd=2.4.* \
    && rm -rf /var/lib/apt/lists/*
```
`--no-install-recommends` 只安裝必需的依賴。刪除 `/var/lib/apt/lists` 中的軟體套件索引可以減小鏡像體積，下次安裝時 `apt-get update` 會重新下載索引。

> 注意：官方的 Debian 和 Ubuntu 鏡像會自動執行 `apt-get clean`，無須明確呼叫。

##### 使用管道

`RUN` 指令預設用 `/bin/sh -c` 執行命令，只根據管道中最後一個命令的退出碼判斷是否成功。例如，下面的指令即使下載失敗，建構也會繼續：

```docker
RUN curl -fsSL https://example.com/data | wc -l > /number
```
需要讓管道中任一命令失敗時都中止建構，應啟用 `pipefail`。Debian 和 Ubuntu 的 `/bin/sh` 是 dash，部分版本不支援該選項，可以改用 Bash：

```docker
RUN ["/bin/bash", "-c", "set -o pipefail && curl -fsSL https://example.com/data | wc -l > /number"]
```

#### CMD

`CMD` 指令指定容器啟動時預設執行的程式和參數，大多數情況下應使用 `CMD ["executable", "param1", "param2"]` 形式。例如，Apache 服務的鏡像可以使用 `CMD ["apache2", "-DFOREGROUND"]`。

> 注意：exec 形式是 JSON 陣列，**必須用雙引號**。寫成 `CMD ['apache2', '-DFOREGROUND']` 並不會報錯，但 Docker 解析不出 JSON，會退回 shell 形式執行整串字元，導致啟動失敗。參見 [7.4 CMD](../07_dockerfile/7.4_cmd.md)。

對於不提供服務的鏡像，`CMD` 可以啟動一個互動式環境，例如 `CMD ["python"]`、`CMD ["perl", "-de0"]` 或 `CMD ["php", "-a"]`。這樣，執行 `docker run -it python:3.14-slim` 就會直接進入 Python 解釋器。`CMD ["param", "param"]` 形式只為 `ENTRYPOINT` 提供預設參數，僅在鏡像的使用者熟悉 `ENTRYPOINT` 的工作方式時使用。

#### EXPOSE

`EXPOSE` 指令宣告容器監聽的連接埠，應當使用應用的慣用連接埠。例如，提供 Apache Web 服務的鏡像使用 `EXPOSE 80`，提供 MongoDB 服務的鏡像使用 `EXPOSE 27017`。

`EXPOSE` 不會發布連接埠。需要從外部訪問時，使用者應在執行 `docker run` 時用 `-p` 選項指定連接埠對應。

#### ENV

`ENV` 可以將安裝的程式加入 `PATH` 環境變數。例如，設定 `ENV PATH=/usr/local/nginx/bin:$PATH` 後，`CMD ["nginx"]` 就能找到程式。它也可以設定服務所需的環境變數，比如 Postgres 的 `PGDATA`。

版本號宜集中定義，更新時只改一處。只在建構時使用的版本號用 `ARG` 定義，容器執行時期也要讀取的才用 `ENV`：

```docker
ARG PG_VERSION=18.7
ARG PG_SHA256=<發布頁提供的校驗值>

RUN set -eux; \
    curl -fSLo /tmp/postgres.tar.xz "https://example.com/postgres-${PG_VERSION}.tar.xz"; \
    echo "${PG_SHA256}  /tmp/postgres.tar.xz" | sha256sum -c -; \
    mkdir -p /usr/local/postgres; \
    tar -xJf /tmp/postgres.tar.xz -C /usr/local/postgres --strip-components=1; \
    rm /tmp/postgres.tar.xz

ENV PATH=/usr/local/postgres/bin:$PATH
```

`ENV` 設定的值會保留在鏡像中，即使在後面的 `RUN` 指令中執行 `unset`，從鏡像啟動的容器仍能讀到它。因此，不要用 `ENV` 傳遞密碼等敏感資訊；只在安裝過程中使用的變數，應在同一條 `RUN` 指令中設定和使用。

#### ADD 和 COPY

從建構上下文或其他建構階段複製檔案時，使用 `COPY`，它只做複製，行為明確。`ADD` 還會自動解壓本地 tar 包，並支援從 URL 和 Git 倉庫獲取文件，只在需要這些功能時使用。

如果多個步驟使用建構上下文中的不同文件，應分別複製，而不是一次複製全部文件。這樣，每個步驟的快取只在相關檔案變化時失效。例如：

```docker
COPY requirements.txt /tmp/

RUN pip install --requirement /tmp/requirements.txt

COPY . /tmp/
```
如果將 `COPY . /tmp/` 放在 `RUN` 指令之前，目錄中任何文件的變化都會導致依賴重新安裝。

只在某條 `RUN` 指令中臨時使用的文件，可以改用繫結掛載，文件不會留在鏡像中：

```docker
RUN --mount=type=bind,source=requirements.txt,target=/tmp/requirements.txt \
    pip install --requirement /tmp/requirements.txt
```

下載公開的遠端檔案時，官方文件推薦使用 `ADD`，因為它能在遠端檔案變化時使快取失效，還可以用 `--checksum` 校驗內容。從 URL 下載的壓縮包預設不解壓。Dockerfile 語法 1.17 起可加 `--unpack=true` 直接解壓（見 [7.3 節](../07_dockerfile/7.3_add.md)）；使用舊語法時，應在單獨的建構階段中下載和解壓，避免壓縮包留在最終鏡像裡：

```docker
FROM alpine:3.24 AS src
ADD --checksum=sha256:<校驗和> https://example.com/big.tar.xz /tmp/big.tar.xz
RUN mkdir -p /usr/src/things \
    && tar -xJf /tmp/big.tar.xz -C /usr/src/things

FROM alpine:3.24
COPY --from=src /usr/src/things /usr/src/things
```
如果下載時需要認證、請求頭或重試，則使用 `curl` 或 `wget`，並在同一條 `RUN` 指令中完成下載、解壓和清理。

#### ENTRYPOINT

`ENTRYPOINT` 適合用來設定鏡像的主命令，使鏡像可以像命令一樣執行，並由 `CMD` 提供預設選項。

例如，下面的鏡像提供了命令列工具 `s3cmd`：

```docker
ENTRYPOINT ["s3cmd"]

CMD ["--help"]
```
不帶參數執行時期，顯示命令幫助：

```bash
$ docker run s3cmd
```
也可以提供參數來執行某個操作：

```bash
$ docker run s3cmd ls s3://mybucket
```
如果啟動前還需要執行初始化等步驟，可以將 `ENTRYPOINT` 設定為輔助指令碼。例如，Postgres 官方鏡像的啟動指令碼可以簡化為：

```bash
#!/bin/bash
set -e

if [ "$1" = 'postgres' ]; then
    chown -R postgres "$PGDATA"

    if [ -z "$(ls -A "$PGDATA")" ]; then
        gosu postgres initdb
    fi

    exec gosu postgres "$@"
fi

exec "$@"
```
> 注意：指令碼用內建命令 `exec` 啟動最終的程式，使它替換 shell 成為容器中 PID 為 1 的行程，從而能夠接收 `docker stop` 等命令發送的信號。

將指令碼複製到鏡像中，並設定為 `ENTRYPOINT`：

```docker
COPY --chmod=755 docker-entrypoint.sh /

ENTRYPOINT ["/docker-entrypoint.sh"]
```
這樣，使用者可以用幾種不同的方式執行鏡像。

先在宿主機的環境變數 `POSTGRES_PASSWORD` 中設定測試密碼，再啟動 Postgres：

```bash
$ docker run --rm -e POSTGRES_PASSWORD="${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD}" postgres:18-alpine
```
也可以向 Postgres 傳遞參數：

```bash
$ docker run --rm postgres:18-alpine postgres --help
```
還可以執行其他程式，比如 Bash：

```bash
$ docker run --rm -it postgres:18-alpine bash
```

#### VOLUME

`VOLUME` 指令宣告需要存放在資料卷中的目錄，適合資料庫檔案、使用者上傳的文件等會在執行時期變化的內容。使用者啟動容器時沒有掛載該目錄，Docker 就會建立匿名卷，因此鏡像文件中應說明如何掛載命名卷，詳見 [7.8 VOLUME](../07_dockerfile/7.8_volume.md)。

#### USER

如果服務不需要 root 權限，應使用 `USER` 指令切換到非 root 使用者。先在 `Dockerfile` 中建立使用者和使用者組，例如 `RUN groupadd -r postgres && useradd --no-log-init -r -g postgres postgres`。

> 注意：自動分配的 UID 和 GID 可能在重新建構鏡像後改變。如果資料卷的權限等設定依賴它們，應明確指定。

避免在鏡像中安裝或使用 `sudo`，它的 TTY 和信號轉發行為難以預料，容易引發問題。如果需要先以 root 使用者完成初始化，再以非 root 使用者執行服務，可以使用 [gosu](https://github.com/tianon/gosu)。

避免用 `USER` 頻繁地來回切換使用者，以免 `Dockerfile` 難以理解。

#### WORKDIR

`WORKDIR` 應始終使用絕對路徑。需要切換目錄時使用 `WORKDIR`，不要反覆書寫 `RUN cd ... && do-something` 這類難以閱讀和維護的指令。

### 官方鏡像範例

編寫 Dockerfile 時可以參考官方鏡像的寫法。[docker-library/docs](https://github.com/docker-library/docs) 中各鏡像的 `README.md` 列出了每個標記對應的 Dockerfile 連結。
