## 常見錯誤處理

下表中的錯誤資訊以 Docker Engine 29.x 為準，舊版本的措辭可能不同。

| 錯誤資訊 / 現象 | 可能原因 | 解決方案 |
| :--- | :--- | :--- |
| `failed to connect to the docker API at unix:///var/run/docker.sock; check if the path is correct and if the daemon is running`（舊版本為 `Cannot connect to the Docker daemon ...`） | Docker 服務未啟動，或當前 context 指向了其他地址 | Linux：`sudo systemctl start docker`<br>macOS/Windows：啟動 Docker Desktop<br>用 `docker context ls` 檢查當前 context |
| `permission denied while trying to connect to the docker API at unix:///var/run/docker.sock` | 當前使用者無權訪問 Docker 套接字 | 臨時使用 `sudo docker ...`，或確認風險後執行 `sudo usermod -aG docker $USER` 並重新登入。加入 `docker` 使用者組等同於獲得 root 權限，安全要求較高的環境應優先評估 rootless 模式 |
| `failed to resolve reference "...": ...: not found`，使用經典鏡像儲存時為 `manifest for ... not found: manifest unknown` | 鏡像標記不存在 | 檢查標記拼寫，並在 Docker Hub 上確認該鏡像有此標記 |
| 拉取鏡像時出現 `connection refused` | 網路不通或鏡像源無法訪問 | 檢查網路和代理，或組態[鏡像加速器](../../03_install/3.9_mirror.md) |
| `Bind for 0.0.0.0:8080 failed: port is already allocated` | 宿主機連接埠已被其他容器佔用 | 用 `docker ps --filter publish=8080` 找到該容器並停止，或換用其他連接埠（`-p 8081:80`） |
| `failed to bind host port 0.0.0.0:8080/tcp: address already in use` | 宿主機連接埠已被其他行程佔用 | 用 `sudo lsof -i :8080` 找到該行程，確認後停止，或換用其他連接埠 |
| `exec /app: exec format error` | 鏡像架構與宿主機不匹配（如在 x86 上執行 ARM 鏡像），或指令碼缺少 shebang | 用 `docker image inspect --format '{{.Architecture}}'` 檢查鏡像架構，拉取或用 `docker buildx` 建構對應架構的鏡像；指令碼應以 `#!/bin/sh` 等開頭 |
| `exec /entrypoint.sh: no such file or directory`，但文件確實存在 | 找不到指令碼的解釋器或程式依賴的動態連結庫 | 檢查 shebang 指定的解釋器是否存在（Alpine 預設沒有 `bash`），指令碼是否使用了 Windows 換行符（CRLF），程式是否依賴 Alpine 沒有的 glibc |
| `iptables: No chain/target/match by that name` | 防火牆服務多載後清除了 Docker 建立的規則 | 重啟 Docker 服務以重建規則：`sudo systemctl restart docker` |
| 容器內無法訪問外網 | DNS 組態有誤，或宿主機防火牆攔截了轉發 | 按[網路連線問題](../debug.md)中的步驟排查 |
