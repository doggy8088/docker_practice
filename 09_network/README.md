# 第九章 網路組態

本章介紹容器之間、容器與宿主機、容器與外部網路如何通信，以及如何隔離它們。

## 概述

在 Linux 上，Docker 啟動時會建立預設網橋 `docker0`，未指定網路的容器都連線到它：

![容器 A 和容器 B 通過 veth 對連線宿主機的 docker0 網橋，訪問網際網路的流量經宿主機轉發，從物理網卡 eth0 發出](./_images/bridge-overview.svg)

## 本章內容

* [組態 DNS](9.1_dns.md)
* [網路型別](9.2_network_types.md)
* [自訂網路](9.3_custom_network.md)
* [容器互聯](9.4_container_linking.md)
* [外部訪問容器](9.5_port_mapping.md)
* [網路隔離](9.6_network_isolation.md)
* [進階網路組態](9.7_advanced_networking.md)
