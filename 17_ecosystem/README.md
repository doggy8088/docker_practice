# 第十七章 容器其他生態

本章介紹 Docker 之外的常用容器工具與執行時期。各項目更新較快，使用前應查閱官方發布說明，確認版本相容性。

## 本章內容

* [Fedora CoreOS 簡介](17.1_coreos_intro.md)
  * 自動更新的最小化容器作業系統。

* [Fedora CoreOS 安裝](17.2_coreos_install.md)
  * 編寫 Butane 組態，並用它完成安裝。

* [Podman](17.3_podman.md)
  * 無守護行程、命令列與 Docker 相容的容器引擎。

* [Buildah](17.4_buildah.md)
  * 可用 Dockerfile 或 Shell 指令碼建構鏡像的工具。

* [Skopeo](17.5_skopeo.md)
  * 在鏡像倉庫之間檢查和複製鏡像的工具。

* [containerd](17.6_containerd.md)
  * Docker 和許多 Kubernetes 叢集使用的容器執行時期。

* [安全容器執行時期](17.7_secure_runtime.md)
  * 用虛擬機器或使用者態內核加強隔離的方案，包括 Kata Containers 和 gVisor。

* [WebAssembly](17.8_wasm.md)
  * Wasm 與容器的區別，以及通過 containerd 執行 Wasm 的方法。

## Docker 的相關產品

除本書介紹的 Engine、Buildx 和 Compose 外，Docker 公司還提供以下功能與服務，本章不展開：

* [Docker Model Runner](https://docs.docker.com/ai/model-runner/)：在 Docker Desktop 或 Docker Engine 中執行本地 AI 模型，提供與 OpenAI、Ollama 相容的 API。
* [Docker Build Cloud](https://docs.docker.com/build-cloud/)：在雲端 BuildKit 上建構鏡像，並在團隊內共享建構快取。
* [Docker Offload](https://docs.docker.com/offload/)：把容器的建構和執行轉移到雲端，適合無法使用巢狀虛擬化的開發環境。
* [Enhanced Container Isolation](https://docs.docker.com/desktop/enterprise/hardened-desktop/enhanced-container-isolation/)：Docker Desktop 企業功能，通過使用者命名空間、限制敏感掛載和攔截系統呼叫加強容器隔離。
