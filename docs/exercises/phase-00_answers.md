# 演習 Phase 0 の解答

[問題に戻る](phase-00.md)

これは一例です。同じことが確認できていれば、書き方が違っても正解です。

## 演習 1・2(`HelloControllerTest.java`)

クラスの中にメソッドを追加します。

```java
  @Test
  void レスポンスの形式はJSONである() throws Exception {
    mockMvc
        .perform(get("/api/hello"))
        .andExpect(content().contentTypeCompatibleWith(MediaType.APPLICATION_JSON));
  }

  @Test
  void POSTでアクセスすると405が返る() throws Exception {
    mockMvc.perform(post("/api/hello")).andExpect(status().isMethodNotAllowed());
  }
```

ファイルの上の方に、次の `import` を追加します。

```java
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;

import org.springframework.http.MediaType;
```

**壊し方の例**:`@GetMapping("/api/hello")` を `@RequestMapping("/api/hello")`(どの方法も受け付ける。`import` も必要)に変えると、演習 2 が失敗します。

## 演習 3・4(`App.test.tsx`)

`describe` の中に追加します。

```tsx
  it('APIがエラーを返したらエラーメッセージが表示される', async () => {
    // 本文は正しい形にして、「状態コードを見ているか」だけを確かめる
    vi.spyOn(globalThis, 'fetch').mockResolvedValue(
      new Response(JSON.stringify({ message: 'エラー中の本文' }), {
        status: 500,
      }),
    )

    render(<App />)

    expect(await screen.findByRole('alert')).toHaveTextContent(
      'サーバーに接続できませんでした',
    )
  })

  it('通信そのものに失敗したらエラーメッセージが表示される', async () => {
    vi.spyOn(globalThis, 'fetch').mockRejectedValue(
      new TypeError('Failed to fetch'),
    )

    render(<App />)

    expect(await screen.findByRole('alert')).toHaveTextContent(
      'サーバーに接続できませんでした',
    )
  })
```

## 解説

### 「失敗しなかったら、なぜ?」

`new Response(null, { status: 500 })` のように **本文を空にする** と、`if (!res.ok)` の行を消してもテストは成功します。
空の本文を `res.json()` で読もうとして失敗し、結局 `.catch` に進むためです。
つまりそのテストは、「状態コードを確認していること」を **確かめられていません**。

本文を正しい形にすると、行を消したときにテストが失敗するようになります。
**テストが本当に何を確認しているかは、壊してみると分かります。**

### 演習 3 と 4 を両方テストする意味

画面は同じでも、**通る処理の道筋が違います**(状態コードの判定と、`fetch` 自体の失敗)。片方だけが壊れることがあります。
