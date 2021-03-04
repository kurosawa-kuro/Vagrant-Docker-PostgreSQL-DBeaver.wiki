# Dockerディレクトリに入る

```
ls -la
cd docker
pwd
ls -la
```

# Dockerコンテナを起動
```
docker-compose up -d
```

この時点で自動的に下記が実行され、データベースにテーブルとレコードが挿入される
[setup.sql](https://github.com/kurosawa-kuro/Vagrant-Docker-PostgreSQL-DBeaver/blob/main/docker/initdb/setup.sql)

# Dockerコンテナに入る
```
docker exec -it postgres_container /bin/bash
```

# psql（CUI DB クライアント）に入る
ユーザーとデータベース名を指定する必要がある

```
psql -U <ユーザー名> <データベース名>
psql -U user first_tutorial
```

|  ラベル  |  データ  |
| ---- | ---- |
|  ユーザー名  |  user  |
|  パスワード  |  password  |
|  データベース名  |  first_tutorial  |
|  ポート番号  |  5432  |

# データベース一覧を表示

```
\l
```
# テーブル一覧を表示

```
\dt
```
# 抽出する

```
SELECT  * FROM users;
SELECT  * FROM posts;
SELECT  users.name, posts.title FROM users, posts WHERE users.id = posts.user_id;
```

# psqlを終了する

```
\q
```

## 参考
[PostgreSQL チートシート 入門](https://qiita.com/yusk24/items/e102f3660120ff4fa5e0)