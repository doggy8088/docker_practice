## 本章小結

本章介紹了容器網路的型別、名稱解析、對外發布和隔離：

| 概念 | 要點 |
|------|------|
| **DNS 組態** | 自訂網路使用內嵌 DNS 解析容器名；預設 bridge 網路不支援 |
| **網路型別** | bridge（預設）、host、none、overlay、macvlan、ipvlan |
| **自訂網路** | 推薦使用，可單獨設定參數，可隨時連線或斷開容器 |
| **容器互聯** | 同一自訂網路內用容器名直接訪問，不需要發布連接埠 |
| **連接埠對應** | `-p 宿主機連接埠:容器連接埠` 預設對所有地址開放，本機服務綁定 `127.0.0.1` |
| **防火牆** | ufw 不限制已發布的連接埠；用 `DOCKER-USER` 鏈限制來源 |
| **網路隔離** | 不同 bridge 網路之間預設隔離，容器可以同時接入多個網路 |
| **Overlay 網路** | 基於 VXLAN 跨主機通信，依賴 Swarm，資料預設不加密 |
| **--link** | 在預設 bridge 網路上已棄用，使用自訂網路替代 |

### 延伸閱讀

- [組態 DNS](9.1_dns.md)：自訂 DNS 設定
- [網路型別](9.2_network_types.md)：Bridge、Host、None 等網路模式
- [自訂網路](9.3_custom_network.md)：建立和管理自訂網路
- [容器互聯](9.4_container_linking.md)：容器間通信方式
- [外部訪問容器](9.5_port_mapping.md)：連接埠發布與防火牆
- [網路隔離](9.6_network_isolation.md)：網路劃分與跨網路通信
- [進階網路組態](9.7_advanced_networking.md)：Overlay 網路與 Compose 服務發現
- [EXPOSE 指令](../07_dockerfile/7.9_expose.md)：在 Dockerfile 中宣告連接埠
- [Compose 網路](../11_compose/11.5_compose_file.md)：Compose 中的網路組態
---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
