## Node.js

### 基本資訊

[Node.js](https://en.wikipedia.org/wiki/Node.js) 是 JavaScript 執行時期，常用於開發伺服器端和網路應用。

該倉庫位於 [Docker Hub 的 Node.js 官方鏡像頁](https://hub.docker.com/_/node/)。具體可用版本以 Docker Hub 上的 tags 列表為準。

### 使用方法

在項目中建立一個 Dockerfile。下例假定項目包含 `package-lock.json`，入口檔案為 `server.js`，監聽 `8888` 連接埠，請按實際情況修改。

```docker
FROM node:24-alpine

WORKDIR /usr/src/app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

COPY . .

USER node
EXPOSE 8888
CMD ["node", "server.js"]
```
在 `.dockerignore` 中排除 `node_modules`，然後建構鏡像並啟動容器。

```bash
$ docker build -t my-nodejs-app:1.0 .
$ docker run -it --rm --name my-running-app -p 8888:8888 my-nodejs-app:1.0
```
也可以不建構鏡像，直接執行當前目錄中的指令碼。

```bash
$ docker run -it --rm \
    --name my-running-script \
    --mount type=bind,src="$(pwd)",target=/usr/src/myapp \
    -w /usr/src/myapp \
    node:24-alpine \
    node your-daemon-or-script.js
```

### Dockerfile

請到 [Node.js 官方鏡像文件目錄](https://github.com/docker-library/docs/tree/master/node) 查看。
