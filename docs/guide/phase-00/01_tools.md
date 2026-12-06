# Phase 0-1 開発ツールの準備

[← Phase 0 の目次へ](README.md) | [次:0-2 リポジトリの作成 →](02_repository.md)

## このステップのゴール

開発に必要なツールがすべて PC に入り、コマンドで呼び出せる状態にします。

| ツール | 役割 | 現在の状態(2026-11-29 に確認) | やること |
|---|---|---|---|
| Git | 変更履歴の管理 | 2.56 が入っている | 設定の確認だけ |
| Java 21 | バックエンドを動かす | 21.0.13 が入っている | 確認だけ |
| Node.js 26 | フロントエンドを動かす | **24.22 が入っている** | **26 に入れ替える** |
| GitHub CLI(`gh`) | GitHub をコマンドで操作する | **入っていない** | **インストールする** |
| Docker Desktop | コンテナを動かす | 入っているが **起動していない** | **起動する** |
| VS Code 拡張機能 | 編集を助ける | Java・Spring 用は入っている | 足りない分を入れる |

---

## Step 1. PowerShell を開く

**ターミナル** は、文字でコマンドを打ち込んでコンピューターを操作する画面です。Windows では **PowerShell** を使います。

1. キーボードの `Windows` キーを押す
2. `powershell` と入力する
3. 「Windows PowerShell」をクリックする

> VS Code の中でも使えます。メニューの「ターミナル」→「新しいターミナル」で開くと、画面の下に PowerShell が出てきます。

**この手順書のコマンドの使い方**

- 灰色の枠の中のコマンドを **1 つずつ** コピーし、PowerShell に貼り付けて `Enter` を押します
- 「期待される結果」と見比べて、同じような表示になったか確かめてから次へ進みます

---

## Step 2. Git の設定を確認する

**なぜ?** コミットには「誰が変更したか」として名前とメールアドレスが記録されます。設定されていないとコミットできません。

```powershell
git --version
```

**期待される結果**

```
git version 2.56.0.windows.4
```

```powershell
git config --global user.name
```

```powershell
git config --global user.email
```

**期待される結果**:自分の名前とメールアドレスが表示されます。

何も表示されなければ、次のコマンドで設定します(`"..."` の中を自分のものに書き換えてください)。

```powershell
git config --global user.name "あなたの名前(英字推奨)"
```

```powershell
git config --global user.email "GitHub に登録したメールアドレス"
```

> **メールアドレスを公開したくない場合**:GitHub の「Settings → Emails」に表示される `xxxx@users.noreply.github.com` という形のアドレスを使えます。

次に、新しく作るリポジトリの最初のブランチ名を `main` にします。

```powershell
git config --global init.defaultBranch main
```

**期待される結果**:何も表示されません(エラーが出なければ成功です)。

---

## Step 3. Java 21 を確認する

```powershell
java -version
```

**期待される結果**

```
openjdk version "21.0.13" 2026-10-20 LTS
OpenJDK Runtime Environment Temurin-21.0.13+9 (build 21.0.13+9-LTS)
OpenJDK 64-Bit Server VM Temurin-21.0.13+9 (build 21.0.13+9-LTS, mixed mode, sharing)
```

```powershell
$env:JAVA_HOME
```

**期待される結果**

```
C:\Program Files\Eclipse Adoptium\jdk-21.0.13.9-hotspot\
```

> **JAVA_HOME** …… 「Java がどこにインストールされているか」を示す環境変数。Maven など、Java を使うツールがこれを見て Java を探します。

---

## Step 4. Node.js を 24 から 26 に入れ替える

**なぜ?** Node.js 24 は 2026-10 に「メンテナンス期間」(重大な修正だけが出る期間)に入りました。今もっとも積極的にサポートされている LTS は 26 です([ADR-0003](../../design/adr/0003-nodejs-version.md))。

> **LTS(Long Term Support)** …… 長い期間、安全のための修正が提供されるバージョン。学習でも仕事でも、基本は LTS を選びます。
> **winget** …… Windows に付いているソフトのインストール用コマンド。

### 4-1. 今の Node.js 24 をアンインストールする

```powershell
winget uninstall --id OpenJS.NodeJS.24
```

**期待される結果**:「このアプリに変更を加えることを許可しますか?」という画面が出たら「はい」を選びます。最後に次のように表示されます。

```
正常にアンインストールされました
```

### 4-2. Node.js LTS(26)をインストールする

```powershell
winget install --id OpenJS.NodeJS.LTS
```

**期待される結果**

```
見つかりました Node.js (LTS) [OpenJS.NodeJS.LTS] バージョン 26.13.1
...
インストールが完了しました
```

> `OpenJS.NodeJS.LTS` は「そのときの LTS」を表すパッケージです。将来 `winget upgrade` を実行すると、次の LTS に上がることがあります。

### 4-3. PowerShell を開き直して確認する

**なぜ開き直すの?** PowerShell は、起動したときにコマンドの場所(PATH という環境変数)を読み込みます。インストールした後は、開き直さないと新しいコマンドが見つかりません。

PowerShell をいったん閉じて、もう一度開いてから実行します(VS Code のターミナルを使っている場合は、**VS Code ごと** 閉じて開き直します)。

```powershell
node --version
```

**期待される結果**

```
v26.13.1
```

```powershell
Get-ExecutionPolicy
```

`RemoteSigned`、`Bypass`、`Unrestricted` のどれかなら、そのまま次へ進みます。`Restricted` なら次を実行します(確認されたら `Y`)。

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

> **なぜ?** Windows の PowerShell は、既定ではスクリプトの実行を禁止しています。`npm` はスクリプトとして呼び出されるため、そのままだとエラーになります。この設定は「自分のユーザーに限り、自分の PC で作ったスクリプトは実行してよい。インターネットから取ってきたスクリプトは署名が必要」という意味です。元に戻すには `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Undefined` を実行します。

```powershell
npm --version
```

**期待される結果**:`11.x.x` のようなバージョン番号が表示されます。

> **npm** …… Node.js に付いている、JavaScript のライブラリ(部品)を取ってきて管理する道具。

---

## Step 5. GitHub CLI をインストールしてログインする

**なぜ?** GitHub のリポジトリ作成やプルリクエストの作成を、ブラウザを開かずにコマンドでできるようになります。また、`git push` のときのログインも引き受けてくれます。

### 5-1. インストールする

```powershell
winget install --id GitHub.cli
```

**期待される結果**:`インストールが完了しました` と表示されます。

PowerShell を開き直してから確認します。

```powershell
gh --version
```

**期待される結果**

```
gh version 2.106.0 (...)
```

### 5-2. GitHub にログインする

```powershell
gh auth login
```

質問が順番に出てきます。矢印キーで選んで `Enter` を押します。

| 質問 | 選ぶもの |
|---|---|
| Where do you use GitHub? | `GitHub.com` |
| What is your preferred protocol for Git operations on this host? | `HTTPS` |
| Authenticate Git with your GitHub credentials? | `Yes` |
| How would you like to authenticate GitHub CLI? | `Login with a web browser` |

`First copy your one-time code: XXXX-XXXX` と表示されたら、そのコードを覚えて(コピーして)`Enter` を押します。ブラウザが開くので、GitHub にログインしてコードを入力し、許可します。

**期待される結果**

```
✓ Authentication complete.
✓ Logged in as あなたのユーザー名
```

確認します。

```powershell
gh auth status
```

**期待される結果**:`✓ Logged in to github.com account あなたのユーザー名` が表示されます。

---

## Step 6. Docker Desktop を起動する

**なぜ?** `docker` コマンドは、裏で動いている「Docker エンジン」に命令を送るだけの道具です。Docker Desktop を起動しないとエンジンが動かず、コマンドが失敗します。

1. `Windows` キーを押して `docker` と入力し、「Docker Desktop」をクリックする
2. 初回は利用規約の確認やサインインを求められることがあります(サインインはしなくても使えます)
3. 画面の左下が **緑色で「Engine running」** になるまで待つ(1〜2 分かかることがあります)

確認します。

```powershell
docker info --format "{{.ServerVersion}}"
```

**期待される結果**

```
29.9.3
```

実際にコンテナを 1 つ動かしてみます。

```powershell
docker run --rm hello-world
```

**期待される結果**(最初の行はダウンロードの表示です)

```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
...
Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```

> `--rm` は「終わったらコンテナを自動で削除する」という意味です。何が起きたかは [教科書 14 章](../../textbook/14_docker.md) の「イメージとコンテナ」を読み返してみてください。

> Docker Desktop の設定(右上の歯車)→「General」→「Start Docker Desktop when you sign in to your computer」にチェックを入れると、PC の起動時に自動で起動します。

---

## Step 7. VS Code の拡張機能を入れる

**なぜ?** エラーをその場で教えてくれたり、テストをボタンで実行できたりして、作業がとても楽になります。

Java と Spring Boot 用の拡張機能(Extension Pack for Java、Spring Boot Extension Pack)はすでに入っています。残りを入れます。

```powershell
code --install-extension dbaeumer.vscode-eslint
```

```powershell
code --install-extension esbenp.prettier-vscode
```

```powershell
code --install-extension vitest.explorer
```

```powershell
code --install-extension ms-azuretools.vscode-containers
```

```powershell
code --install-extension github.vscode-github-actions
```

```powershell
code --install-extension bierner.markdown-mermaid
```

**期待される結果**:それぞれ `Extension '...' was successfully installed.` と表示されます。

| 拡張機能 | 何をしてくれるか |
|---|---|
| ESLint | TypeScript のコードの問題点をエディタ上で教えてくれる |
| Prettier | 保存したときにコードの見た目を自動で整える |
| Vitest | フロントエンドのテストをボタンで実行できる |
| Container Tools | 動いているコンテナを一覧で見られる |
| GitHub Actions | CI の設定ファイルの書き間違いを教えてくれる |
| Markdown Preview Mermaid Support | このドキュメントの図(Mermaid)を VS Code のプレビューで表示する |

> Markdown のプレビュー:`.md` ファイルを開いて `Ctrl + Shift + V` を押すと、図や表が整った状態で読めます。

---

## 動作確認

次のコマンドを 1 つずつ実行し、すべてバージョンが表示されれば完了です。

```powershell
git --version
```

```powershell
java -version
```

```powershell
node --version
```

```powershell
gh --version
```

```powershell
docker compose version
```

| コマンド | 期待される結果 |
|---|---|
| `git --version` | `git version 2.56.0...` |
| `java -version` | `openjdk version "21.0.13"...` |
| `node --version` | `v26.13.1` |
| `gh --version` | `gh version 2.106.0...` |
| `docker compose version` | `Docker Compose version v5.7.1` |

---

## よくあるエラーと対処法

### `このシステムではスクリプトの実行が無効になっているため、ファイル ...
pm.ps1 を読み込むことができません`

- **対処**:Step 4-3 の `Set-ExecutionPolicy` を実行する

### `'node' は、内部コマンドまたは外部コマンド...として認識されていません` / `The term 'node' is not recognized`

- **読み方**:「`node` というコマンドが見つからない」という意味です
- **原因**:インストール直後で、PowerShell が新しい PATH を読み込んでいない
- **対処**:PowerShell(または VS Code)を閉じて開き直す。それでもだめなら PC を再起動する

### `failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine`

- **読み方**:「Docker エンジンへの通り道(`npipe` = Windows のプロセス間の通り道)につながらなかった」という意味です
- **原因**:Docker Desktop が起動していない、または起動中
- **対処**:Docker Desktop を起動し、「Engine running」になるまで待ってからやり直す

### Docker Desktop が「WSL 2 installation is incomplete」などと表示して起動しない

- **原因**:Docker が使う WSL 2 が入っていない、または古い
- **対処**:PowerShell で `wsl --update` を実行してから、PC を再起動する

### `winget uninstall` で `指定された条件に一致するパッケージが見つかりませんでした`

- **原因**:Node.js が winget 以外の方法で入っている
- **対処**:「設定 → アプリ → インストールされているアプリ」から Node.js をアンインストールしてから、Step 4-2 に進む

### `gh auth login` でブラウザが開かない

- **対処**:表示された URL(`https://github.com/login/device`)を自分でブラウザに貼り付けて開き、コードを入力する

---

## 完了チェックリスト

- [ ] `git config --global user.name` と `user.email` が設定されている
- [ ] `java -version` が 21.0.13 を表示する
- [ ] `node --version` が v26 を表示し、`npm --version` もエラーにならない
- [ ] `gh auth status` でログイン済みになっている
- [ ] `docker run --rm hello-world` で `Hello from Docker!` が表示された
- [ ] VS Code の拡張機能を入れた

[次:0-2 リポジトリの作成 →](02_repository.md)
