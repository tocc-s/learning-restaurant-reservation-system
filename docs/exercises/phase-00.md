# 演習 Phase 0:異常系のテストを書く

[解答](phase-00_answers.md) は、**自分で書いて、実行してから** 見てください。

Phase 0 で書いたテストは、主に「うまくいく場合(正常系)」でした。ここでは、返事の形式の確認と「うまくいかない場合(異常系)」を足します。

## 進め方

1. テストを書く
2. 実行して、成功することを確認する
3. **本体のコードをわざと壊して、そのテストが失敗することを確認する**(失敗しないテストは、何も確認していないかもしれません)
4. 本体を元に戻す
5. [テストケース表](../test/phase-00_test-cases.md) に、テスト名と結果を記入する

## 演習 1:返事の形式は JSON(バックエンド)

`HelloControllerTest.java` にテストを追加します。

- 確認すること:`GET /api/hello` の返事の形式(Content-Type)が JSON である
- ヒント:`content().contentTypeCompatibleWith(...)` と `MediaType.APPLICATION_JSON`
- `import` が必要です。VS Code では、赤い波線の上で `Ctrl + .` を押すと候補が出ます

## 演習 2:POST は受け付けない(バックエンド)

- 確認すること:`POST /api/hello` を送ると、状態コードが 405 になる
- ヒント:`post(...)` と `status().isMethodNotAllowed()`

## 演習 3:サーバーがエラーを返したとき(フロントエンド)

`App.test.tsx` の `describe` の中にテストを追加します。

- 確認すること:API が状態コード 500 を返すと、「サーバーに接続できませんでした」が表示される
- ヒント:`new Response(..., { status: 500 })`、`await screen.findByRole('alert')`、`toHaveTextContent(...)`
- 挑戦:`App.tsx` の `if (!res.ok) throw ...` の行を消して、テストが失敗するか確かめてください。**失敗しなかったら、なぜでしょうか?**

## 演習 4(任意):通信そのものが失敗したとき(フロントエンド)

- 確認すること:`fetch` 自体が失敗しても、同じ文が表示される
- ヒント:`mockRejectedValue(...)`

## 考えてみよう

演習 3 と 4 は、利用者には同じ画面に見えます。それでも両方テストする意味はあるでしょうか?
