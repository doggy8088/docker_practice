## 本章小結

**選擇基礎鏡像，先確認依賴能否執行，再比較體積和維護期。**

* BusyBox 把常用命令整合在一個文件中，沒有套件管理器，適合臨時除錯。
* Alpine 體積小，使用 musl libc 和 `apk`；依賴只提供 glibc 二進制時不宜遷移。
* Debian 和 Ubuntu 使用 glibc 和 `apt`，軟體套件豐富，安裝軟體前要先執行 `apt-get update`。
* CentOS Linux 已停止維護，新項目可按需選用 AlmaLinux、Rocky Linux、UBI 或 CentOS Stream。
* Fedora 的軟體版本較新，每個版本只維護約 13 個月，適合開發和測試。
---

> 📝 **發現錯誤或有改進建議？** 歡迎提交 [Issue](https://github.com/doggy8088/docker_practice/issues) 或 [PR](https://github.com/doggy8088/docker_practice/pulls)。
