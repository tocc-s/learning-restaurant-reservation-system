# ADR-0004 ESLint + Prettier を使い、TypeScript は 6.0 系にする

- 状態:採用(2026-11-29)
- 決めた人:学習者(Lint の選択)

## 背景

Vite のひな形(create-vite 9.4.0)は、Lint に oxlint、言語に TypeScript 7.0 を使う。

## 選択肢

| | ESLint + Prettier | oxlint + Prettier |
|---|---|---|
| 良い点 | 現場で最もよく使われ、資料が多い | ひな形のままで、とても速い |
| 弱い点 | 入れ替え作業が必要 | 新しく、資料が少ない |

## 決定

**ESLint + Prettier** を使う。

あわせて、TypeScript は **6.0 系(`~6.0`)** にする。ESLint の TypeScript 対応(typescript-eslint 8.74.0)が `typescript >=4.8.4 <6.1.0` を条件にしていて、7.0 ではインストールに失敗するため。

## 影響

- typescript-eslint が TypeScript 7 に対応したら、上げられるか見直す
- 確認する方法:`npm view typescript-eslint peerDependencies`
