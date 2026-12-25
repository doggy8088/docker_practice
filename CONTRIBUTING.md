## 如何貢獻

選擇一個已有的 [Issue](https://github.com/doggy8088/docker_practice/issues)，或建立新的 Issue 說明要修改的內容，並留言告知你準備處理，以免重複工作。

在 GitHub 上將項目 [`fork`](https://github.com/doggy8088/docker_practice/fork) 到自己的帳戶下，然後 `clone` 到本地，並設定 Git 使用者資訊。以下命令以帳戶名 `docker_user` 為例。

```bash
$ git clone git@github.com:docker_user/docker_practice.git

$ cd docker_practice
```

修改內容後提交，並推送到自己的倉庫。提交訊息應包含對應的 Issue 號和修改說明。

```bash
# 修改內容

$ git commit -a -s

# 提交訊息範例：Fix issue #235: correct the installation path

$ git push
```

在 GitHub 上[提交 Pull Request](https://github.com/doggy8088/docker_practice/pulls)，等待維護者審閱。

定期將上游倉庫的更新同步到自己的倉庫，其中新增 `upstream` 的命令只需執行一次。變基後需要強制推送，推送前應確認不會覆蓋他人的提交。

```bash
$ git remote add upstream https://github.com/doggy8088/docker_practice

$ git fetch upstream

$ git rebase upstream/master

$ git push --force-with-lease origin master
```

## 排版規範

本書遵循[中文文案排版指北](https://github.com/mzlogin/chinese-copywriting-guidelines)。
