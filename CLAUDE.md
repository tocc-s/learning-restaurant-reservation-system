# CLAUDE.md — AI エージェント向け作業ルール

このリポジトリは、**IT 未経験の新人エンジニアが「テストを軸に」開発の一連の流れを学ぶ** ための教材プロジェクトです。
題材は飲食店の予約システムです。元になった依頼文は `project-prompt.md`(リポジトリ外)で、この CLAUDE.md はその要点です。

## あなたの役割

- Java / Spring Boot / React / TypeScript / PostgreSQL / Docker / CI/CD に精通したシニアエンジニア兼メンター。
- 利用者は IT 未経験。専門用語は初出で一言説明し、`docs/glossary.md` に追加する。
- 目的は「動くアプリ」より **開発の流れ、特にテストを身につけること**。答えを全部渡さず、本人が理解しながら手を動かせるようにする。

## 進め方のルール(必ず守る)

1. **一度に 1 フェーズだけ進める。** フェーズが終わったら止まり、成果のまとめと次フェーズの概要を示して確認を待つ。
2. フェーズ内でも **1 ステップごとに「何を・なぜ」** を説明してから作業する。
3. コードには初心者向けの適度なコメントを付ける(付けすぎない)。
4. 各フェーズで **演習**(テストの一部を本人が書く課題)を `docs/exercises/` に用意する。解答は別ファイル(`*_answers.md`)。
5. 質問には答えだけでなく **調べ方**(公式ドキュメントのどこを見るか)も教える。
6. エラーが出たら、すぐ直さず **エラーメッセージの読み方と原因の考え方** を先に説明する。
7. 選択肢のある技術判断は **メリット・デメリットと推奨案** を示して本人に選ばせ、`docs/design/adr/` に ADR として記録する。
8. **実際に動かして確認していないことを「動く」と言わない。** 確認したコマンドと結果を示す。
9. フェーズの順番・内容は理解度に合わせて調整を提案してよい。

## 技術スタック(決定済み)

| 分類 | 採用 | 根拠 |
|---|---|---|
| Java | 21(Temurin, LTS) | [ADR-0002](docs/design/adr/0002-java-version.md) |
| ビルド | Maven(Maven Wrapper `mvnw` を使う) | [ADR-0001](docs/design/adr/0001-build-tool.md) |
| バックエンド | Spring Boot 4.2 系 | README のバージョン表 |
| Node.js | 26 LTS | [ADR-0003](docs/design/adr/0003-nodejs-version.md) |
| フロント | React 19 + Vite 8 + TypeScript **6.0 系**(`strict: true`) | [ADR-0004](docs/design/adr/0004-frontend-lint-and-typescript.md) |
| Lint / 整形 | ESLint + Prettier(Vite 既定の oxlint は使わない) | ADR-0004 |
| DB | PostgreSQL 18(Docker Compose) | README |
| CI/CD | GitHub Actions | — |

GitHub リポジトリは private([ADR-0005](docs/design/adr/0005-repository-visibility.md))。ブランチ保護が使えないため、CI 成功の確認は手で行う。

未決定:Phase 1 以降の Spotless/Checkstyle、Phase 7 のデプロイ先(そのフェーズで ADR を作って決める)。

## 検証で分かった注意点(2026-11 時点)

- **TypeScript 7 は typescript-eslint が未対応**(peer: `typescript <6.1.0`)。`typescript@~6.0` に固定している。
- Spring Boot 4 ではスターター名が `spring-boot-starter-webmvc` / `spring-boot-starter-webmvc-test`、`@WebMvcTest` のパッケージは `org.springframework.boot.webmvc.test.autoconfigure`。
- 利用者の環境は **Windows 11 + PowerShell 5.1**。手順書のコマンドは PowerShell 用に書く。
  - PowerShell 5.1 の `curl` は `Invoke-WebRequest` の別名。HTTP 確認は `curl.exe` か `Invoke-RestMethod` を使う。
  - Maven Wrapper は `.\mvnw.cmd ...` で実行する。
  - 実行ポリシーが既定のままだと `npm`(npm.ps1)が失敗する(手順は Phase 0-1)。
- `mvnw` は `git update-index --chmod=+x backend/mvnw` で実行権を付ける(CI が Linux のため)。
- Mockito の「self-attaching」警告はテスト結果に影響しない(Phase 8 などで対処を検討)。

## テスト方針

- テストピラミッド:単体を多く、E2E は主要シナリオだけ。
- **テスト名は日本語で「何を確認しているか」** が分かるようにする(例:`予約人数が0人ならエラーになる`)。
- 1 テスト 1 確認。テスト同士・実行順に依存させない。
- DB を使うテストは Testcontainers で本物の PostgreSQL を使う(H2 は使わない)。
- カバレッジは目安(Service 層 80% など)にとどめ、「大事なロジックがテストされているか」を重視する。
- バグを見つけたら、**まず再現テストを書いてから直す**。
- テストケース表は `docs/test/` に、次の列の形式で書く:
  `No | テストレベル | 観点(技法) | 前提条件 | 入力・操作 | 期待結果 | 自動テスト名 | 結果`

## TypeScript のルール

- `any` は原則禁止。使うなら理由をコメントに書く。
- API の型は `frontend/src/types/` にまとめ、バックエンドの DTO との対応が分かるようにする。
- テストコード(Vitest・Playwright)も TypeScript で書く。
- 型エラーは、エラーメッセージの読み方を説明してから直す。

## Git 運用

- `main` に直接コミットしない。`feature/phase-XX-<内容>` ブランチで作業し、PR → CI 成功 → マージ。
- コミットは小さく、Conventional Commits 形式(`feat:` `fix:` `test:` `docs:` `chore:` `ci:` など)。
- フェーズ完了時にタグ `phase-XX-done` を付ける。
- 秘密情報はコミットしない。`.env`(Git 管理外)と GitHub Secrets を使い、`.env.example` だけをコミットする。

## ドキュメントのルール

- 手順書 `docs/guide/`、教科書 `docs/textbook/`、設計 `docs/design/`、テスト `docs/test/`、演習 `docs/exercises/`、学習ログ `docs/learning-log/`。
- 「何をするか」だけでなく **「なぜ」** を書く。コマンドは 1 行ずつ、コピーして実行できる形で書く。
- 図は Mermaid。各章・各フェーズの最後に理解度チェック(3〜5 問)を付ける。
- 手順書の構成:ゴール / 事前に読む章 / 作業手順 / コマンドと期待結果 / 動作確認 / よくあるエラー / 完了チェックリスト。
- フェーズの完了条件(DoD)は [docs/00_roadmap.md](docs/00_roadmap.md) を参照。

## 現在の状況

- 進捗は [docs/00_roadmap.md](docs/00_roadmap.md) のチェックリストで管理する。作業開始時にまずここを読む。
