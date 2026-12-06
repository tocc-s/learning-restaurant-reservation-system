# Phase 0-3 Docker Compose で PostgreSQL を起動する

[← 0-2 リポジトリの作成](02_repository.md) | [Phase 0 の目次](README.md) | [次:0-4 バックエンド →](04_backend.md)

## このステップのゴール

- `docker compose up -d` だけで PostgreSQL 18.7 が起動する
- パスワードは `.env`(Git 管理外)に書かれていて、コミットされていない
- コンテナを作り直しても、データが残ることを確認できている

> **PostgreSQL** …… 世界中で広く使われている、無料のデータベース管理システム(RDBMS)。データを表(テーブル)の形で保存します。
> Phase 0 では「起動して、つながることの確認」までを行います。アプリからつなぐのは Phase 1 です。

## 事前に読む教科書

- [第 14 章 Docker の基本](../../textbook/14_docker.md)

---

## Step 1. 設定の見本ファイル `.env.example` を作る

**なぜ?** 「どんな設定が必要か」をほかの人(や未来の自分)に伝えるためです。本物のパスワードは書かず、見本の値だけを書いて **コミットします**。

リポジトリのいちばん上のフォルダに `.env.example` を作り、次の内容を保存します。

```dotenv
# PostgreSQL の設定(見本)
# このファイルをコピーして .env を作り、値を書き換えて使う
POSTGRES_USER=reservation
POSTGRES_PASSWORD=change-me
POSTGRES_DB=reservation
# PC 側のポート番号。5432 がほかのソフトで使われているときは 15432 などに変える
POSTGRES_PORT=5432
```

---

## Step 2. 本物の設定ファイル `.env` を作る

```powershell
Copy-Item .env.example .env
```

VS Code で `.env` を開き、`POSTGRES_PASSWORD` の値を自分で考えたパスワード(英数字)に書き換えて保存します。

```dotenv
POSTGRES_PASSWORD=ここを自分のパスワードに
```

`.env` がコミットの対象から外れていることを確かめます。

```powershell
git status
```

**期待される結果**:`.env.example` は表示されますが、**`.env` は表示されません**(`.gitignore` で除外されているため)。

```
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .env.example
```

> もし `.env` が表示されたら、[0-2 の Step 3](02_repository.md#step-3-gitignore-を作る) の `.gitignore` を見直してください。

---

## Step 3. `docker-compose.yml` を作る

リポジトリのいちばん上のフォルダに `docker-compose.yml` を作り、次の内容を保存します。
**YAML は字下げ(スペース 2 つずつ)に意味があります。** コピーするときに字下げが崩れないよう注意してください。

```yaml
# 開発用の環境をまとめて定義するファイル
# 起動: docker compose up -d   停止: docker compose down
services:
  db:
    # PostgreSQL の公式イメージ。再現性のためバージョンを固定する
    image: postgres:18.7
    ports:
      # PC 側のポート:コンテナ側のポート(.env の POSTGRES_PORT がなければ 5432)
      - "${POSTGRES_PORT:-5432}:5432"
    environment:
      # 値は .env から読み込む。設定し忘れたら起動時にエラーで教えてくれる
      POSTGRES_USER: ${POSTGRES_USER:?set POSTGRES_USER in .env}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}
      POSTGRES_DB: ${POSTGRES_DB:?set POSTGRES_DB in .env}
    volumes:
      # データをボリューム db-data に保存し、コンテナを消しても残るようにする
      - db-data:/var/lib/postgresql
    healthcheck:
      # 「DB が接続を受け付けられる状態か」を 5 秒おきに確認する
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  db-data:
```

| 書き方 | 意味 |
|---|---|
| `${POSTGRES_PORT:-5432}` | `.env` の値を使う。なければ `5432` |
| `${POSTGRES_USER:?メッセージ}` | `.env` の値を使う。なければ **メッセージを出して止まる** |
| `$${POSTGRES_USER}` | `$$` は「Compose では置き換えず、コンテナの中でそのまま `$` として使う」という意味 |
| `healthcheck` | コンテナが「起動した」だけでなく「使える状態か」を確かめる仕組み |

---

## Step 4. PostgreSQL を起動する

Docker Desktop が起動している(Engine running)ことを確認してから実行します。

```powershell
docker compose up -d
```

**期待される結果**(初回はイメージのダウンロードがあるので少し時間がかかります。表示の形は多少違うことがあります)

```
[+] Running 4/4
 ✔ db Pulled
 ✔ Network learning-restaurant-reservation-system_default  Created
 ✔ Volume learning-restaurant-reservation-system_db-data   Created
 ✔ Container learning-restaurant-reservation-system-db-1   Started
```

> Compose は、フォルダ名をプロジェクト名として使います。そのため、コンテナやボリュームの名前の頭に `learning-restaurant-reservation-system` が付きます。

---

## Step 5. 状態を確認する

```powershell
docker compose ps
```

**期待される結果**:`STATUS` が `Up ... (healthy)` になっていれば成功です。`(health: starting)` のときは、数秒待ってからもう一度実行します。

```
NAME                                        IMAGE           ...   STATUS                   PORTS
learning-restaurant-reservation-system-db-1  postgres:18.7   ...   Up 20 seconds (healthy)  0.0.0.0:5432->5432/tcp
```

ログ(動作の記録)も見てみます。

```powershell
docker compose logs db
```

**期待される結果**:最後の方に次の行があります。

```
... LOG:  database system is ready to accept connections
```

---

## Step 6. データベースにつないで SQL を実行する

**なぜ?** 「起動した」ことと「本当に使える」ことは別だからです。実際に SQL を送って、返事が返ってくることを確かめます。

> **SQL** …… データベースに命令を送るための言葉。詳しくは教科書 7 章で学びます。
> **psql** …… PostgreSQL に付いている、SQL を打ち込むための道具。コンテナの中に入っています。

次のコマンドの `reservation` の部分は、`.env` の `POSTGRES_USER` と `POSTGRES_DB` に合わせます(見本のままなら、そのままで動きます)。

```powershell
docker compose exec db psql -U reservation -d reservation -c "SELECT version();"
```

**期待される結果**

```
                                    version
-------------------------------------------------------------------------------
 PostgreSQL 18.7 (Debian 18.7-1.pgdg13+1) on x86_64-pc-linux-gnu, compiled by ...
(1 row)
```

> `exec db` は「動いている `db` コンテナの中で、続くコマンドを実行する」という意味です。

---

## Step 7. ボリュームの効果を確かめる(体験)

**なぜ?** [教科書 14 章](../../textbook/14_docker.md) の「コンテナを消してもボリュームのデータは残る」を、自分の目で確かめるためです。

### 7-1. テスト用のテーブルを作って、データを 1 件入れる

```powershell
docker compose exec db psql -U reservation -d reservation -c "CREATE TABLE memo (text varchar(100)); INSERT INTO memo VALUES ('消えないはず');"
```

**期待される結果**

```
CREATE TABLE
INSERT 0 1
```

### 7-2. コンテナを削除する

```powershell
docker compose down
```

**期待される結果**:`Container ... Removed` と表示されます(`Volume` は削除されません)。

### 7-3. もう一度起動して、データが残っているか見る

```powershell
docker compose up -d
```

```powershell
docker compose exec db psql -U reservation -d reservation -c "SELECT * FROM memo;"
```

**期待される結果**:コンテナは新しく作り直されたのに、データが残っています。

```
     text
--------------
 消えないはず
(1 row)
```

> 文字化けした場合は、PowerShell で `chcp 65001` を実行してから、もう一度試してください(表示の問題で、データは正しく保存されています)。

### 7-4. 体験用のテーブルを片付ける

```powershell
docker compose exec db psql -U reservation -d reservation -c "DROP TABLE memo;"
```

**期待される結果**

```
DROP TABLE
```

---

## Step 8. コミットする

```powershell
git add .env.example docker-compose.yml
```

```powershell
git status
```

**期待される結果**:`.env.example` と `docker-compose.yml` が `new file:` に表示され、`.env` はどこにも表示されません。

```powershell
git commit -m "chore: PostgreSQL を Docker Compose で起動できるようにする"
```

---

## 動作確認

- [ ] `docker compose ps` で `(healthy)` と表示される
- [ ] `SELECT version();` で `PostgreSQL 18.7` と表示される
- [ ] `docker compose down` → `up -d` の後もデータが残っていた
- [ ] `git status` で `.env` が表示されない

---

## よくあるエラーと対処法

### `Bind for 0.0.0.0:5432 failed: port is already allocated`

- **読み方**:「PC の 5432 番ポートは、すでに誰かが使っている」という意味です
- **原因**:PC に PostgreSQL が直接インストールされている、または別のコンテナが 5432 番を使っている
- **対処**:`.env` の `POSTGRES_PORT=15432` に変えて `docker compose up -d` をやり直す(つなぐときのポートも 15432 になります)

### `required variable POSTGRES_USER is missing a value: set POSTGRES_USER in .env`

- **読み方**:「必要な変数 `POSTGRES_USER` に値がない」という意味です。Step 3 で書いたメッセージがそのまま表示されています
- **原因**:`.env` がない、置き場所が違う、または変数名を書き間違えている
- **対処**:`docker-compose.yml` と同じフォルダに `.env` があるかを `Get-ChildItem -Force` で確認する(`-Force` を付けると、名前が `.` で始まるファイルも表示されます)

### `psql: error: ... FATAL:  password authentication failed` / `role "xxx" does not exist`

- **原因**:最初に起動した後で、`.env` のユーザー名やパスワードを変えた。**PostgreSQL のイメージは、ボリュームが空のとき(初回)にしか、環境変数からユーザーを作りません**
- **対処**:中のデータが消えてもよければ、ボリュームごと削除して作り直す

```powershell
docker compose down -v
```

```powershell
docker compose up -d
```

### `in 18+, these Docker images are configured to store database data in a format ...`

- **原因**:ボリュームの置き場所を `/var/lib/postgresql/data` にしている。PostgreSQL 18 のイメージから、置き場所の決まりが変わりました
- **対処**:Step 3 のとおり `db-data:/var/lib/postgresql` にする

### `failed to connect to the docker API ...`

- **対処**:Docker Desktop を起動する([0-1 のよくあるエラー](01_tools.md#よくあるエラーと対処法))

---

## 完了チェックリスト

- [ ] `.env.example` と `.env` を作った(`.env` はコミットしていない)
- [ ] `docker-compose.yml` を作り、PostgreSQL が `(healthy)` で起動した
- [ ] psql で SQL を実行できた
- [ ] ボリュームの効果を体験した
- [ ] コミットした

[次:0-4 バックエンド →](04_backend.md)
