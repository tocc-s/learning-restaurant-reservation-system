# Phase 0-5 フロントエンド:Hello World 画面と最初のテスト

[← 0-4 バックエンド](04_backend.md) | [Phase 0 の目次](README.md) | [次:0-6 CI →](06_ci.md)

## このステップのゴール

- React + TypeScript のプロジェクトが `frontend/` にできている
- 画面が、バックエンドの `/api/hello` から受け取った挨拶を表示する
- テスト・型チェック・Lint・整形チェックのコマンドがそろっている

## 先に知っておく言葉

| 用語 | 一言説明 |
|---|---|
| **フロントエンド** | ブラウザで動き、利用者が見て操作する部分 |
| **React** | 画面を「コンポーネント(部品)」の組み合わせで作るライブラリ |
| **Vite** | 開発用サーバーとビルドを担当する道具 |
| **TypeScript** | JavaScript に「型」を足した言語。型の間違いを実行前に見つけられる |
| **state** | コンポーネントが覚えている値。変わると画面が描き直される |
| **Lint(ESLint)** | コードの問題になりやすい書き方を指摘する道具 |
| **整形(Prettier)** | 改行や引用符などの見た目を自動でそろえる道具 |

---

> `npm` がスクリプト実行のエラーになる場合は、[0-1 の Step 4-3](01_tools.md#4-3-powershell-を開き直して確認する) を確認してください。

---

## Step 1. ひな形を作る

```powershell
cd H:\Files_E\Repositories\learning-restaurant-reservation-system
```

```powershell
npm create vite@9.4.0 frontend -- --template react-ts --no-interactive
```

- `react-ts` は「React + TypeScript」のひな形という意味です
- `Need to install the following packages ... Ok to proceed?` と聞かれたら `y`

**期待される結果**:`Done. Now run:` と表示され、`frontend` フォルダができます。

```powershell
cd frontend
```

```powershell
npm install
```

**期待される結果**:`found 0 vulnerabilities`(脆弱性が 0 件)のように表示されます。

> **脆弱性** …… 悪用されると危険な、ソフトウェアの弱点。件数が出たら、内容を確認してから対処します。

---

## Step 2. ツールを入れ替える・追加する

**なぜ?** ひな形は Lint に `oxlint`、TypeScript に 7.0 を使っていますが、このプロジェクトでは ESLint と TypeScript 6.0 を使います([ADR-0004](../../design/adr/0004-frontend-lint-and-typescript.md))。

oxlint を外します。

```powershell
npm uninstall oxlint
```

```powershell
Remove-Item .oxlintrc.json
```

TypeScript を 6.0 系にします。

```powershell
npm install -D typescript@~6.0
```

テストの道具を追加します。

```powershell
npm install -D vitest jsdom @testing-library/react @testing-library/dom @testing-library/jest-dom @testing-library/user-event
```

Lint と整形の道具を追加します。

```powershell
npm install -D eslint @eslint/js typescript-eslint eslint-plugin-react-hooks eslint-plugin-react-refresh globals prettier eslint-config-prettier
```

> `-D` は「開発中だけ使う道具」という印です。利用者に届けるアプリには含まれません。
> `~6.0` は「6.0.x の範囲なら更新してよい」という指定です。

---

## Step 3. 設定ファイルを書く

すべて `frontend/` の中で作業します。

### 3-1. `package.json` の `scripts` を書き換える

`"scripts": { ... }` の部分を、次の内容に置き換えます(ほかの部分は変えません)。

```json
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "test": "vitest run",
    "test:watch": "vitest",
    "typecheck": "tsc -b",
    "lint": "eslint .",
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  },
```

### 3-2. `tsconfig.app.json` で `strict` を有効にする

`"compilerOptions": { ... }` の中の `/* Linting */` の下に、次の 1 行を追加します。

```json
    "strict": true,
```

> **strict** …… 型チェックを厳しくする設定。`null` になるかもしれない値を、そのまま使うと教えてくれます。

### 3-3. `vite.config.ts` を置き換える

```ts
/// <reference types="vitest/config" />
import react from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

// https://vite.dev/config/
export default defineConfig({
  plugins: [react()],
  server: {
    // 開発中、/api で始まるリクエストを Spring Boot(8080番)へ転送する
    proxy: {
      '/api': 'http://localhost:8080',
    },
  },
  test: {
    // ブラウザの代わりに jsdom(Node 上で動く疑似ブラウザ)でテストする
    environment: 'jsdom',
    setupFiles: './src/test/setup.ts',
  },
})
```

> **なぜ proxy が必要?** 画面(5173 番)と API(8080 番)はポートが違うため、ブラウザは安全のために直接の通信を制限します(**CORS** という仕組み)。開発中は Vite に中継してもらうことで解決します。

```mermaid
sequenceDiagram
    participant B as ブラウザ
    participant V as Vite(5173)
    participant S as Spring Boot(8080)
    B->>V: GET /api/hello
    V->>S: そのまま転送
    S-->>V: {"message": "..."}
    V-->>B: {"message": "..."}
```

### 3-4. `src/test/setup.ts` を作る

```ts
// toBeInTheDocument() などの「画面向けの確認メソッド」を使えるようにする
import '@testing-library/jest-dom/vitest'
import { cleanup } from '@testing-library/react'
import { afterEach } from 'vitest'

// テストごとに画面を片付け、テスト同士が影響し合わないようにする
afterEach(() => {
  cleanup()
})
```

### 3-5. `eslint.config.js` を作る

```js
import js from '@eslint/js'
import prettier from 'eslint-config-prettier'
import reactHooks from 'eslint-plugin-react-hooks'
import reactRefresh from 'eslint-plugin-react-refresh'
import { defineConfig, globalIgnores } from 'eslint/config'
import globals from 'globals'
import tseslint from 'typescript-eslint'

export default defineConfig([
  // ビルド結果のフォルダはチェックしない
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      js.configs.recommended,
      tseslint.configs.recommended,
      reactHooks.configs.flat.recommended,
      reactRefresh.configs.vite,
      // Prettier と役割がかぶる「見た目」のルールを無効にする(整形は Prettier に任せる)
      prettier,
    ],
    languageOptions: {
      globals: globals.browser,
    },
  },
])
```

### 3-6. `.prettierrc.json` を作る

```json
{
  "semi": false,
  "singleQuote": true
}
```

### 3-7. `.prettierignore` を作る

```text
dist
node_modules
coverage
```

---

## Step 4. テストを先に書く(Red)

`src/App.test.tsx` を作ります。

```tsx
import { render, screen } from '@testing-library/react'
import { afterEach, describe, expect, it, vi } from 'vitest'
import App from './App'

describe('App', () => {
  afterEach(() => {
    vi.restoreAllMocks()
  })

  it('タイトルが表示される', () => {
    // Arrange: fetch を「何も返さず待ち続ける偽物」に差し替える(本物のサーバーに行かないように)
    vi.spyOn(globalThis, 'fetch').mockReturnValue(new Promise(() => {}))

    // Act
    render(<App />)

    // Assert
    expect(
      screen.getByRole('heading', { name: '飲食店予約システム' }),
    ).toBeInTheDocument()
  })

  it('APIから受け取ったメッセージが表示される', async () => {
    // Arrange: fetch が決まった JSON を返すように差し替える(スタブ)
    vi.spyOn(globalThis, 'fetch').mockResolvedValue(
      new Response(
        JSON.stringify({ message: 'Hello, Restaurant Reservation!' }),
      ),
    )

    // Act
    render(<App />)

    // Assert: findBy〜 は表示されるまで少し待ってくれる
    expect(
      await screen.findByText('Hello, Restaurant Reservation!'),
    ).toBeInTheDocument()
  })
})
```

### 読み方

| 部分 | 意味 |
|---|---|
| `describe` / `it` | テストのまとまり / 1 件のテスト |
| `render(<App />)` | テスト用の疑似ブラウザに、画面を描く |
| `screen.getByRole(...)` | 画面から「見出し」などの役割で要素を探す。**利用者の見え方に近い探し方** です |
| `findByText` | 文字が表示されるまで待って探す(通信など、時間がかかるもの向け) |
| `vi.spyOn(...)` | 本物の `fetch`(通信する機能)を偽物に差し替える(**テストダブル**) |

**なぜ偽物にするのか?** テストの結果が、バックエンドが起動しているかに左右されないようにするためです。

```powershell
npm test
```

**期待される結果:2 件とも失敗します。**

```
× タイトルが表示される
× APIから受け取ったメッセージが表示される
...
TestingLibraryElementError: Unable to find an accessible element with the role "heading" and name "飲食店予約システム"
```

ひな形の画面には、まだ「飲食店予約システム」という見出しがないためです。エラーの下には、実際に画面にある要素の一覧が表示されます。

---

## Step 5. 画面を作ってテストを通す(Green)

### 5-1. API の型を定義する

`src/types/hello.ts` を作ります。

```ts
// バックエンドの HelloResponse(Java の record)に対応する型
export type HelloResponse = {
  message: string
}
```

**なぜ別ファイル?** API の形は 1 か所にまとめておくと、バックエンドが変わったときに直す場所が分かりやすくなります。

### 5-2. `src/App.tsx` を置き換える

```tsx
import { useEffect, useState } from 'react'
import type { HelloResponse } from './types/hello'

function App() {
  // message: API から受け取った文字列。受け取るまでは null
  const [message, setMessage] = useState<string | null>(null)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    fetch('/api/hello')
      .then((res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`)
        return res.json() as Promise<HelloResponse>
      })
      .then((data) => setMessage(data.message))
      .catch(() => setError('サーバーに接続できませんでした'))
  }, [])

  return (
    <main>
      <h1>飲食店予約システム</h1>
      {error && <p role="alert">{error}</p>}
      {!error && <p>{message ?? '読み込み中...'}</p>}
    </main>
  )
}

export default App
```

| 部分 | 意味 |
|---|---|
| `useState<string \| null>(null)` | 「文字列か null」を覚える箱。最初は null |
| `useEffect(..., [])` | 画面が最初に表示されたときに 1 回実行する |
| `res.ok` | 状態コードが 200 番台(成功)かどうか |
| `??` | 左が null なら右を使う |
| `role="alert"` | 「注意の知らせ」という役割。テストからも探しやすい |

> 開発中の React は、問題を見つけやすくするために `useEffect` を 2 回実行することがあります(`StrictMode`)。通信が 2 回に見えても、不具合ではありません。

### 5-3. 使わなくなったファイルを削除する

```powershell
Remove-Item src\App.css
```

```powershell
Remove-Item -Recurse src\assets
```

### 5-4. テストを実行する

```powershell
npm test
```

**期待される結果**

```
 Test Files  1 passed (1)
      Tests  2 passed (2)
```

---

## Step 6. 型チェック・Lint・整形・ビルドを通す

CI で実行するものと同じコマンドです。**手元で先に通しておく** と、CI の失敗を減らせます。

まず整形します(ひな形のファイルや、Windows の改行コードもここでそろいます)。

```powershell
npm run format
```

```powershell
npm run format:check
```

**期待される結果**:`All matched files use Prettier code style!`

```powershell
npm run lint
```

```powershell
npm run typecheck
```

**期待される結果**:この 2 つは、エラーがなければコマンド名の表示だけで終わります。

```powershell
npm run build
```

**期待される結果**:`✓ built in ...ms` と表示されます。

| コマンド | 何が見つかるか |
|---|---|
| `format:check` | 見た目の揺れ |
| `lint` | 問題になりやすい書き方 |
| `typecheck` | 型の間違い |
| `test` | **動きの間違い** |
| `build` | 公開用のファイルを作れないこと |

> **型チェックとテストの違い**:型チェックは「文字列のところに数値を入れた」などの形の間違いを見つけます。「表示する文章が違う」「失敗したときにエラーを出さない」といった **動きの間違いは、テストでしか見つけられません**。

---

## Step 7. 画面を実際に表示する

PowerShell のウィンドウを 2 つ使います。

**ウィンドウ 1(バックエンド)**

```powershell
cd H:\Files_E\Repositories\learning-restaurant-reservation-system\backend
```

```powershell
.\mvnw.cmd spring-boot:run
```

**ウィンドウ 2(フロントエンド)**

```powershell
cd H:\Files_E\Repositories\learning-restaurant-reservation-system\frontend
```

```powershell
npm run dev
```

**期待される結果**:`Local: http://localhost:5173/` と表示されます。

ブラウザで http://localhost:5173 を開きます。

**期待される画面**:見出し「飲食店予約システム」と、その下に `Hello, Restaurant Reservation!`。

バックエンドを `Ctrl + C` で止めてから、ブラウザを再読み込みすると、「サーバーに接続できませんでした」と表示されます。**異常な状態の表示も確認できました。**

終わったら、両方のウィンドウで `Ctrl + C` を押します。

---

## Step 8. コミットする

```powershell
cd H:\Files_E\Repositories\learning-restaurant-reservation-system
```

```powershell
git add frontend
```

```powershell
git status
```

**期待される結果**:`frontend/node_modules/` と `frontend/dist/` が **含まれていない** こと。`frontend/package-lock.json` は **含まれている** こと。

> **package-lock.json** …… 実際にインストールされた部品の正確なバージョンの記録。CI で同じものを入れるために、コミットします。

```powershell
git commit -m "feat: Hello 画面とそのテストを追加"
```

---

## 動作確認

- [ ] `npm test` が 2 件成功する
- [ ] `format:check`、`lint`、`typecheck`、`build` がすべて成功する
- [ ] ブラウザで挨拶が表示される
- [ ] バックエンドを止めると、エラーの文が表示される

---

## よくあるエラーと対処法

### `このシステムではスクリプトの実行が無効になっているため、ファイル ...\npm.ps1 を読み込むことができません`

- **対処**:[0-1 の Step 4-3](01_tools.md#4-3-powershell-を開き直して確認する) の `Set-ExecutionPolicy` を実行する

### `npm error code ERESOLVE ... peer typescript@">=4.8.4 <6.1.0"`

- **読み方**:「`typescript-eslint` は TypeScript 6.1 未満が必要なのに、違うバージョンが入っている」という意味です(**peer** = 一緒に使う相手のバージョン指定)
- **対処**:`npm install -D typescript@~6.0` を先に実行する

### `Cannot find module './App.css'` / `Failed to resolve import "./assets/..."`

- **原因**:ファイルは削除したのに、`App.tsx` が古いまま
- **対処**:Step 5-2 の内容に置き換えたか確認する

### `Property 'toBeInTheDocument' does not exist on type ...`

- **読み方**:「`toBeInTheDocument` というものは、この型にはない」という型エラーです
- **原因**:`src/test/setup.ts` がない、または場所が違う

### `format:check` で `Code style issues found`

- **対処**:`npm run format` を実行してから、もう一度確認する

### 画面に「サーバーに接続できませんでした」と出る

- **対処**:バックエンドが起動しているか、`curl.exe http://localhost:8080/api/hello` で確認する

### 「アプリケーション制御ポリシーによってこのファイルがブロックされました」

- **原因**:Windows のセキュリティ機能が、ダウンロードした実行ファイルを止めた可能性があります
- **対処**:メッセージ全文を控えて相談してください。**自己判断でセキュリティ機能を無効にしないでください**

---

## 完了チェックリスト

- [ ] `frontend/` にひな形を作り、ツールを入れ替えた
- [ ] テストを先に書いて、失敗を確認した
- [ ] 画面を作って、テストを成功させた
- [ ] 型チェック・Lint・整形・ビルドが通った
- [ ] ブラウザで表示を確認した
- [ ] コミットした

[次:0-6 CI →](06_ci.md)
