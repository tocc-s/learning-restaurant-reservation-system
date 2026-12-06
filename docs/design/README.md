# 設計ドキュメント

フェーズが進むごとに、このフォルダを育てていきます。

| ドキュメント | 作る時期 |
|---|---|
| 要件定義書(ユーザーストーリー、機能一覧、非機能要件) | Phase 1 |
| 画面一覧・画面遷移図 | Phase 1 |
| ER 図(Mermaid) | Phase 1(最初のテーブルを作るとき) |
| API 一覧(OpenAPI と対応) | Phase 1 |
| [設計判断の記録(ADR)](adr/README.md) | 判断のたびに |

## Phase 0 時点の構成

```mermaid
flowchart LR
    B[ブラウザ] --> F[React / Vite<br>:5173]
    F -- /api を転送 --> S[Spring Boot<br>:8080]
    D[(PostgreSQL<br>:5432)]
```

| 画面 | 内容 |
|---|---|
| トップ | 見出しと、API から受け取った挨拶を表示 |

| API | 内容 | 返事 |
|---|---|---|
| `GET /api/hello` | 動作確認用 | `{"message": "Hello, Restaurant Reservation!"}` |

テーブルは、まだありません。
