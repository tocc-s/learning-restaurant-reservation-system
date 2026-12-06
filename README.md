# 飲食店予約システム(テストを軸に学ぶ MVP 開発)

飲食店向けの予約システムを、**1 機能ずつ「テストまで完了した小さな完成品(MVP)」として積み上げながら**、開発の一連の流れを学ぶプロジェクトです。

- **お客様**:メニューを見て、予約する・確認する・変更する・キャンセルする
- **店舗スタッフ**:ログインして予約を管理する

> **MVP(Minimum Viable Product)** …… 「最小限だけど、使えて、品質が確認できている状態」のこと。
> このプロジェクトでは、各フェーズの終わりに「動く + テストが通る + CI が緑」の状態を作ります。

---

## ドキュメントの読み方

はじめての人は、次の順番で読んでください。

```mermaid
flowchart LR
    A[README<br>今ここ] --> B[ロードマップ<br>docs/00_roadmap.md]
    B --> C[教科書<br>なぜそうするのか]
    C --> D[手順書<br>やり方]
    D --> E[演習<br>自分で書く]
    E --> F[学習ログ<br>振り返り]
```

| 種類 | 場所 | 中身 |
|---|---|---|
| ロードマップ | [docs/00_roadmap.md](docs/00_roadmap.md) | 全フェーズの一覧と進捗チェックリスト |
| 教科書 | [docs/textbook/](docs/textbook/README.md) | 概念・理論(**なぜ**そうするのか) |
| 手順書 | [docs/guide/](docs/guide/) | フェーズごとの作業手順(**どう**やるのか) |
| 設計 | [docs/design/](docs/design/README.md) | 要件定義、画面、ER 図、API、設計判断の記録(ADR) |
| テスト | [docs/test/](docs/test/README.md) | テスト計画、テストケース表、テスト結果 |
| 演習 | [docs/exercises/](docs/exercises/) | 自分でテストを書く課題と解答 |
| 学習ログ | [docs/learning-log/](docs/learning-log/README.md) | 学んだこと・つまずいたことの記録 |
| 用語集 | [docs/glossary.md](docs/glossary.md) | 出てきた専門用語の一覧 |

**手順書と教科書の関係**:手順書の冒頭に「事前に読む教科書の章」が書いてあります。先に教科書で「なぜ」を知ってから、手順書で手を動かします。

---

## 技術スタックとバージョン

2026-11-29 時点で各公式サイトを確認して決めました。選んだ理由は [設計判断の記録(ADR)](docs/design/adr/README.md) にあります。

### 開発ツール

| ツール | バージョン | 備考 |
|---|---|---|
| Git | 2.56 | |
| Java(Eclipse Temurin) | **21**(LTS) | [ADR-0002](docs/design/adr/0002-java-version.md)。最新の LTS は 25 ですが、インストール済みの 21 を使います |
| Maven | 3.10.2(Maven Wrapper 経由) | [ADR-0001](docs/design/adr/0001-build-tool.md)。インストール不要 |
| Node.js | **26**(LTS) | [ADR-0003](docs/design/adr/0003-nodejs-version.md) |
| Docker Desktop | Docker 29.9 / Compose v5.7 | |
| GitHub CLI(`gh`) | 2.106 | PR 作成などに使う |
| VS Code | 最新 | エディタ |

### バックエンド

| 技術 | バージョン | 使い始めるフェーズ |
|---|---|---|
| Spring Boot | 4.2.0 | Phase 0 |
| Spring Web MVC | Spring Boot に含まれる | Phase 0 |
| JUnit 5 / AssertJ / Mockito / MockMvc | Spring Boot に含まれる | Phase 0 |
| Spring Data JPA / Flyway / PostgreSQL ドライバ | Spring Boot が管理 | Phase 1 |
| Testcontainers | Spring Boot が管理 | Phase 1 |
| JaCoCo | 導入時に最新版を確認 | Phase 1 |
| Spotless または Checkstyle | 導入時に ADR で決定 | Phase 1 |
| springdoc-openapi | 導入時に最新版を確認 | Phase 1 |
| Bean Validation | Spring Boot が管理 | Phase 2 |
| Spring Security | Spring Boot が管理 | Phase 5 |

### フロントエンド

| 技術 | バージョン | 使い始めるフェーズ |
|---|---|---|
| React | 19.3 | Phase 0 |
| Vite | 8.4 | Phase 0 |
| TypeScript | **6.0**(`strict: true`) | Phase 0。7.0 を使わない理由は [ADR-0004](docs/design/adr/0004-frontend-lint-and-typescript.md) |
| Vitest | 5.1 | Phase 0 |
| React Testing Library | 16.3 | Phase 0 |
| ESLint / Prettier | 10.16 / 3.10 | Phase 0 |
| MSW | 導入時に最新版を確認 | Phase 3 |
| Playwright | 導入時に最新版を確認 | Phase 6 |

### インフラ・CI

| 技術 | バージョン |
|---|---|
| PostgreSQL | 18.7(Docker イメージ `postgres:18.7`) |
| GitHub Actions | `actions/checkout@v7`、`actions/setup-java@v6`、`actions/setup-node@v7` |

> 後のフェーズで使うツールは、導入するときにあらためて最新版を確認し、この表を更新します。

---

## 起動方法

> Phase 0 の作業が終わると、ここに書いたコマンドで動くようになります。
> まだ作業していない場合は [Phase 0 の手順書](docs/guide/phase-00/README.md) から始めてください。
> GitHub のリポジトリは **private(非公開)** です。

コマンドはすべて **PowerShell** で、リポジトリのフォルダ(`README.md` がある場所)から実行します。

### 1. データベース(PostgreSQL)を起動する

```powershell
docker compose up -d
```

### 2. バックエンド(Spring Boot)を起動する

```powershell
cd backend
```

```powershell
.\mvnw.cmd spring-boot:run
```

→ http://localhost:8080/api/hello にアクセスできるようになります。

### 3. フロントエンド(React)を起動する(別の PowerShell ウィンドウで)

```powershell
cd frontend
```

```powershell
npm run dev
```

→ http://localhost:5173 をブラウザで開きます。

### テストを実行する

| 対象 | フォルダ | コマンド |
|---|---|---|
| バックエンド | `backend` | `.\mvnw.cmd test` |
| フロントエンド | `frontend` | `npm test` |

---

## ディレクトリ構成

```
.
├── README.md              # このファイル
├── CLAUDE.md              # AI エージェント向けの作業ルール
├── docker-compose.yml     # PostgreSQL などの起動定義(Phase 0 で作成)
├── .github/workflows/     # CI/CD の定義(Phase 0 で作成)
├── backend/               # Spring Boot(Phase 0 で作成)
├── frontend/              # React(Phase 0 で作成)
├── e2e/                   # Playwright(Phase 6 で作成)
└── docs/                  # ドキュメント一式
```
