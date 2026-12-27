## 本章小結

**鏡像由唯讀層疊加而成，應使用 Dockerfile 建構，並用明確的標記或摘要引用。** 本章的常用命令如下：

| 操作 | 命令 |
|------|------|
| 拉取鏡像 | `docker pull 鏡像名:標記` |
| 拉取所有標記 | `docker pull -a 鏡像名` |
| 指定平台 | `docker pull --platform linux/amd64 鏡像名:標記` |
| 用摘要拉取 | `docker pull 鏡像名@sha256:...` |
| 列出鏡像 | `docker image ls` |
| 使用傳統表格檢視 | `docker image ls --format table` |
| 按倉庫名過濾 | `docker image ls nginx` |
| 列出虛懸鏡像 | `docker image ls -f dangling=true` |
| 只輸出 ID | `docker image ls -q` |
| 顯示摘要 | `docker image ls --digests` |
| 自訂格式 | `docker image ls --format "..."` |
| 查看空間佔用 | `docker system df` |
| 刪除指定鏡像 | `docker rmi 鏡像名:標記` |
| 強制刪除 | `docker rmi -f 鏡像名:標記` |
| 刪除虛懸鏡像 | `docker image prune` |
| 刪除未使用鏡像 | `docker image prune -a` |
| 批量刪除 | `docker rmi $(docker image ls -q -f ...)` |
| 把容器保存為鏡像 | `docker commit 容器名 鏡像名:標記` |
| 建構鏡像 | `docker build -t 鏡像名:標記 .` |
| 從 rootfs 壓縮包匯入 | `docker import 文件 鏡像名:標記` |
| 保存和載入鏡像 | `docker save`、`docker load` |

### 延伸閱讀

- [鏡像加速器](../03_install/3.9_mirror.md)：加速鏡像下載
- [Docker Hub](../06_repository/6.1_dockerhub.md)：官方鏡像倉庫
- [鏡像](../02_basic_concept/2.1_image.md)：理解鏡像概念
- [Dockerfile 指令詳解](../07_dockerfile/README.md)：編寫 Dockerfile
- [刪除容器](../05_container/5.6_rm.md)：清理容器
- [資料卷](../08_data/8.1_volume.md)：清理資料卷
---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
