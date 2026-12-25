# 第十五章 Etcd 專案

etcd 是一個分佈式鍵值資料庫，常用於儲存組態資訊和實作服務發現，Kubernetes 也用它保存叢集狀態。本章介紹 etcd 的特點、安裝、叢集搭建和命令列工具。

> **版本說明：** 本章以 etcd 3.7 為準，範例使用 v3.7.5。etcd 項目同時維護最新的三個次版本，即 3.7、3.6 和 3.5；3.4 已於 2026 年 6 月停止維護。其他版本見 [etcd 發布頁](https://github.com/etcd-io/etcd/releases)。

## 本章內容

* [簡介](15.1_intro.md)
* [安裝](15.2_install.md)
* [叢集](15.3_cluster.md)
* [使用 etcdctl](15.4_etcdctl.md)
