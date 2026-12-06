# テスト計画書

## 何を、どのレベルで、どのツールでテストするか

| レベル | 対象 | ツール | 始めるフェーズ |
|---|---|---|---|
| 単体(バックエンド) | クラス・メソッド | JUnit 5、AssertJ、Mockito | Phase 1〜 |
| 結合(バックエンド) | API 〜 DB | Spring Boot Test、MockMvc、Testcontainers | Phase 0〜(Testcontainers は Phase 1〜) |
| 単体(フロントエンド) | コンポーネント・関数 | Vitest、React Testing Library、MSW(Phase 3〜) | Phase 0〜 |
| E2E | 主要な利用シナリオ | Playwright | Phase 6 |

## 方針

- 単体テストを多く、E2E は主要なシナリオに絞る(**テストピラミッド**)
- テスト名は日本語で、何を確認しているかが分かるようにする
- 1 つのテストで確認するのは 1 つのこと。実行順に依存させない
- DB を使うテストは、本物の PostgreSQL(Testcontainers)を使う
- カバレッジは目安にとどめ(例:Service 層 80%)、大事なロジックがテストされているかを重視する。計測は Phase 1 から
- バグを見つけたら、先に再現するテストを書いてから直す

## 機能ごとのテストケースと結果

- [Phase 0](phase-00_test-cases.md)

テスト結果の報告は、各フェーズのテストケース表の下に記録します。
