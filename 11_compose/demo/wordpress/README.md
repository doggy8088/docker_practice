# WordPress Compose 範例

本範例使用 Docker Compose secrets 管理資料庫密碼，啟動前需要先建立密鑰檔案（參見書中 11.8 節）：

```bash
mkdir -p -m 700 secrets
openssl rand -hex 24 > secrets/db_root_password.txt
openssl rand -hex 24 > secrets/db_password.txt
chmod 644 secrets/*.txt
```

然後啟動：

```bash
docker compose up -d
```

注意：`secrets/` 目錄不要提交到版本庫；正式環境應改用平台的密鑰管理能力。
