# Phase 0-2 リポジトリの作成と GitHub への登録

[← 0-1 開発ツールの準備](01_tools.md) | [Phase 0 の目次](README.md) | [次:0-3 データベースの起動 →](03_database.md)

## このステップのゴール

- プロジェクトのフォルダが Git で管理され、最初のコミットが記録されている
- GitHub にリポジトリがあり、PC の内容がアップロード(プッシュ)されている
- Phase 0 の作業用ブランチ `feature/phase-00-setup` に切り替わっている

## 事前に読む教科書

- [第 2 章 Git / GitHub の基本](../../textbook/02_git-github.md)

---

## Step 1. プロジェクトのフォルダに移動する

```powershell
cd H:\Files_E\Repositories\learning-restaurant-reservation-system
```

```powershell
Get-ChildItem
```

**期待される結果**:`docs` フォルダ、`CLAUDE.md`、`README.md` が表示されます。

```
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        2026/11/29     19:30                docs
-a----        2026/11/29     19:30           xxxx CLAUDE.md
-a----        2026/11/29     19:30           xxxx README.md
```

> `cd` は「Change Directory(フォルダを移動する)」、`Get-ChildItem` は「中にあるものの一覧を出す」コマンドです。

---

## Step 2. Git リポジトリにする

**なぜ?** このフォルダの変更履歴を Git で記録できるようにするためです。

```powershell
git init
```

**期待される結果**

```
Initialized empty Git repository in H:/Files_E/Repositories/learning-restaurant-reservation-system/.git/
```

すでに `git init` を実行したことがある場合は `Reinitialized existing Git repository in ...` と表示されます。問題ありません。

> `.git` という隠しフォルダが作られ、ここに履歴が保存されます。**このフォルダは手で触らないでください。**

```powershell
git status
```

**期待される結果**

```
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        CLAUDE.md
        README.md
        docs/

nothing added to commit but untracked files present (use "git add" to track)
```

> **Untracked files** …… 「Git がまだ管理していないファイル」という意味です。

---

## Step 3. `.gitignore` を作る

**なぜ?** パスワードを書いた `.env` や、自動で作られるファイルを、誤ってコミットしないようにするためです([教科書 2 章 8 節](../../textbook/02_git-github.md#8-git-に入れてはいけないものgitignore))。

VS Code でこのフォルダを開きます。

```powershell
code .
```

VS Code の左側のエクスプローラーで、何もないところを右クリック →「新しいファイル」→ `.gitignore` という名前で作り、次の内容を貼り付けて保存します(`Ctrl + S`)。

```gitignore
# ===== 秘密情報(絶対にコミットしない) =====
.env
.env.*
!.env.example

# ===== OS が作るファイル =====
Thumbs.db
.DS_Store

# ===== エディタの個人設定 =====
.idea/
*.iml

# ===== ログ =====
*.log
```

> `!.env.example` の `!` は「ただし、これは除外しない」という意味です。見本ファイルの `.env.example` だけはコミットします。
> `backend/` や `frontend/` のフォルダには、ひな形を作るときにそれぞれ専用の `.gitignore` が付いてきます。

---

## Step 4. `.gitattributes` を作る(改行コードの統一)

**なぜ?** Windows と Linux(CI が動く環境)で改行コードが違うと、スクリプトが動かなかったり、変えていない行が差分に出たりするからです([教科書 2 章 9 節](../../textbook/02_git-github.md#9-windows-で気をつけること改行コード))。

同じように `.gitattributes` というファイルを作り、次の内容を保存します。

```gitattributes
# 基本はすべて LF(Linux・Mac と同じ改行)で保存する
* text=auto eol=lf

# Windows 専用のスクリプトは CRLF にする(Windows で正しく動かすため)
*.cmd text eol=crlf
*.bat text eol=crlf
*.ps1 text eol=crlf

# 画像などは「文字ではない」ので改行の変換をしない
*.png binary
*.jpg binary
*.ico binary
*.jar binary
```

---

## Step 5. 最初のコミットをする

```powershell
git add .
```

> `.` は「このフォルダの中のすべて」という意味です。`.gitignore` に書いたものは自動で除外されます。

```powershell
git status
```

**期待される結果**:緑色で `new file:` が並び、`.gitattributes`、`.gitignore`、`CLAUDE.md`、`README.md`、`docs/...` が表示されます。

```
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   .gitattributes
        new file:   .gitignore
        new file:   CLAUDE.md
        new file:   README.md
        new file:   docs/00_roadmap.md
        ...
```

```powershell
git commit -m "docs: プロジェクトのドキュメント初版を追加"
```

**期待される結果**

```
[main (root-commit) 1a2b3c4] docs: プロジェクトのドキュメント初版を追加
 25 files changed, 2000 insertions(+)
 ...
```

(`1a2b3c4` の部分や数字は、人によって違います)

> **「main に直接コミットしない」ルールなのに、いいの?** ブランチは「どこかのコミットから枝分かれする」ものなので、最初の 1 回だけは main に直接コミットする必要があります。この 1 回だけが例外です。

```powershell
git log --oneline
```

**期待される結果**

```
1a2b3c4 (HEAD -> main) docs: プロジェクトのドキュメント初版を追加
```

---

## Step 6. GitHub にリポジトリを作ってプッシュする

**なぜ?** CI(GitHub Actions)を動かすには、GitHub にリポジトリが必要です。また、PC が壊れてもコードが失われなくなります。

このプロジェクトでは **private(非公開)** にします([ADR-0005](../../design/adr/0005-repository-visibility.md))。自分と、招待した人だけが見られます。

```powershell
gh repo create learning-restaurant-reservation-system --private --source . --remote origin --push
```

| オプション | 意味 |
|---|---|
| `--source .` | 今のフォルダを、このリポジトリの中身として使う |
| `--remote origin` | GitHub のリポジトリを `origin` という名前で登録する(`origin` は慣習的な名前) |
| `--push` | 作った後、すぐにプッシュする |

**期待される結果**

```
✓ Created repository あなたのユーザー名/learning-restaurant-reservation-system on github.com
  https://github.com/あなたのユーザー名/learning-restaurant-reservation-system
✓ Added remote https://github.com/あなたのユーザー名/learning-restaurant-reservation-system.git
✓ Pushed commits to https://github.com/あなたのユーザー名/learning-restaurant-reservation-system.git
```

ブラウザで確認します。

```powershell
gh repo view --web
```

**期待される結果**:ブラウザで GitHub のリポジトリのページが開き、`README.md` の内容が表示されています。

---

## Step 7. Phase 0 の作業用ブランチを作る

**なぜ?** ここから先の作業は、ルールどおり main ではなくブランチで行います。最後にプルリクエストを作って main にマージします。

```powershell
git switch -c feature/phase-00-setup
```

**期待される結果**

```
Switched to a new branch 'feature/phase-00-setup'
```

```powershell
git branch
```

**期待される結果**(`*` が付いているのが今いるブランチです)

```
* feature/phase-00-setup
  main
```

---

## 動作確認

- [ ] `git log --oneline` に最初のコミットが 1 つある
- [ ] GitHub のリポジトリのページに `README.md` が表示され、**Private** の表示がある
- [ ] `git branch` で `* feature/phase-00-setup` になっている

---

## よくあるエラーと対処法

### `fatal: not a git repository (or any of the parent directories): .git`

- **読み方**:「ここは Git のリポジトリではない(親フォルダにも `.git` がない)」という意味です
- **原因**:別のフォルダで Git のコマンドを実行している
- **対処**:Step 1 の `cd` で、プロジェクトのフォルダに移動してからやり直す

### `Author identity unknown ... Please tell me who you are.`

- **原因**:Git に名前とメールアドレスが設定されていない
- **対処**:[0-1 の Step 2](01_tools.md#step-2-git-の設定を確認する) を行う

### `GraphQL: Name already exists on this account (createRepository)`

- **読み方**:「同じ名前のリポジトリがすでにある」という意味です
- **対処**:GitHub で既存のリポジトリを確認する。使っていなければ別の名前にしてコマンドを実行し直す

### `warning: in the working copy of 'xxx', LF will be replaced by CRLF the next time Git touches it`

- **読み方**:エラーではなく警告です。「改行コードを変換します」というお知らせです
- **対処**:Step 4 の `.gitattributes` があれば問題ありません

---

## 完了チェックリスト

- [ ] `.gitignore` と `.gitattributes` を作った
- [ ] 最初のコミットをした
- [ ] GitHub に private のリポジトリを作ってプッシュした
- [ ] `feature/phase-00-setup` ブランチに切り替えた

[次:0-3 データベースの起動 →](03_database.md)
