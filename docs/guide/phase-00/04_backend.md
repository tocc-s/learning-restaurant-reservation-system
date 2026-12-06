# Phase 0-4 バックエンド:Hello World API と最初のテスト

[← 0-3 データベース](03_database.md) | [Phase 0 の目次](README.md) | [次:0-5 フロントエンド →](05_frontend.md)

## このステップのゴール

- Spring Boot のプロジェクトが `backend/` にできている
- `GET /api/hello` が挨拶を JSON で返す
- **テストが失敗する(Red)のを見てから、成功させる(Green)** 体験をしている

## 先に知っておく言葉

| 用語 | 一言説明 |
|---|---|
| **バックエンド** | 画面の裏側で、データの保存や判定をするプログラム。サーバー側で動く |
| **Spring Boot** | Java で Web アプリを作るための土台(フレームワーク) |
| **Maven** | ライブラリの取得・コンパイル・テスト・パッケージ作成をまとめて行うビルドツール |
| **API** | ほかのプログラムから呼び出すための窓口。ここでは URL にアクセスすると JSON が返るもの |
| **JSON** | `{"message":"こんにちは"}` のように、データを文字で表す形式 |
| **Controller** | 届いたリクエストを受け付けて、返事を返す係のクラス |

---

## Step 1. ひな形を作ってもらう(Spring Initializr)

**なぜ?** プロジェクトの初期設定を手で書くのは大変なので、Spring 公式の [Spring Initializr](https://start.spring.io) にひな形を作ってもらいます。

リポジトリのいちばん上のフォルダで実行します。

```powershell
cd H:\Files_E\Repositories\learning-restaurant-reservation-system
```

次のコマンドは長いですが、**1 行です**。まとめてコピーしてください。

```powershell
Invoke-WebRequest -Uri "https://start.spring.io/starter.zip?type=maven-project&language=java&bootVersion=4.2.0&javaVersion=21&groupId=com.example&artifactId=backend&name=backend&packageName=com.example.reservation&dependencies=web" -OutFile backend.zip
```

| URL の中の指定 | 意味 |
|---|---|
| `type=maven-project` | ビルドツールは Maven |
| `bootVersion=4.2.0` | Spring Boot のバージョン |
| `javaVersion=21` | Java のバージョン |
| `packageName=com.example.reservation` | Java のコードを置く「パッケージ(名前の入れ物)」 |
| `dependencies=web` | Web アプリ(API)を作る部品を追加する |

**期待される結果**:何も表示されず、`backend.zip` ができます。

```powershell
Expand-Archive -Path backend.zip -DestinationPath backend
```

```powershell
Remove-Item backend.zip
```

```powershell
Remove-Item backend\HELP.md
```

> 時間がたつと、Spring Initializr が `4.2.0` を受け付けなくなることがあります。その場合はブラウザで https://start.spring.io を開き、選べるバージョンを確認してください。

---

## Step 2. 中身を確認する

```powershell
Get-ChildItem -Force backend
```

**期待される結果**:`.mvn`、`src`、`.gitattributes`、`.gitignore`、`mvnw`、`mvnw.cmd`、`pom.xml` があります。

```
backend/
├── pom.xml                    # プロジェクトの設計図(使うライブラリ、Java のバージョン)
├── mvnw / mvnw.cmd            # Maven Wrapper(Mac・Linux 用 / Windows 用)
└── src/
    ├── main/java/...          # 本番のコード
    ├── main/resources/        # 設定ファイル
    └── test/java/...          # テストのコード
```

> **Maven Wrapper** …… 決まったバージョンの Maven を自動でダウンロードして使うスクリプトです。Maven を自分でインストールしなくてよく、**全員が同じバージョンを使える** のが利点です。

VS Code で `backend/pom.xml` を開いて、`<dependencies>` の中に次の 2 つがあることを確認してください。

| 依存関係 | 役割 |
|---|---|
| `spring-boot-starter-webmvc` | API を作る部品 |
| `spring-boot-starter-webmvc-test`(`<scope>test</scope>`) | テスト用の部品(JUnit、AssertJ、Mockito、MockMvc を含む)。テストのときだけ使う |

---

## Step 3. 最初からあるテストを実行する

**なぜ?** 何も書き換えていない状態で動くことを先に確かめておくと、後でエラーが出たときに「自分の変更が原因だ」と切り分けられます。

```powershell
cd backend
```

```powershell
.\mvnw.cmd test
```

**期待される結果**(初回は部品のダウンロードで数分かかります)

```
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO] BUILD SUCCESS
```

| 表示 | 意味 |
|---|---|
| `Tests run` | 実行したテストの数 |
| `Failures` | 期待と結果が違ったテストの数 |
| `Errors` | テストの途中で想定外の例外が起きた数 |
| `Skipped` | 飛ばした数 |

> `Mockito is currently self-attaching...` や `WARNING: A Java agent has been loaded dynamically` という警告が出ますが、**今は気にしなくて大丈夫です**(テスト結果に影響しません)。

---

## Step 4. テストを先に書く(Red)

**なぜ先に書くの?** 「どう動けば正しいか」を先にはっきりさせるためです。また、**一度失敗するのを見る** ことで、「このテストは、間違っていればちゃんと失敗する」と確かめられます。これは TDD(テスト駆動開発)という進め方の入口です(詳しくは Phase 4)。

VS Code で、次のフォルダに `hello` フォルダを作り、`HelloControllerTest.java` を作ります。

`backend/src/test/java/com/example/reservation/hello/HelloControllerTest.java`

```java
package com.example.reservation.hello;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.test.web.servlet.MockMvc;

// @WebMvcTest: Controller だけを読み込んでテストする(DB などは起動しないので速い)
@WebMvcTest(HelloController.class)
class HelloControllerTest {

  @Autowired private MockMvc mockMvc;

  @Test
  void GETでapi_helloにアクセスすると挨拶メッセージが返る() throws Exception {
    // Act(実行): GET /api/hello を送る
    mockMvc
        .perform(get("/api/hello"))
        // Assert(確認): 200 OK で、message に挨拶が入っている
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.message").value("Hello, Restaurant Reservation!"));
  }
}
```

### 読み方

| 部分 | 意味 |
|---|---|
| `@Test` | 「このメソッドはテストです」という目印 |
| メソッド名 | 日本語で「何を確認しているか」を書く |
| `MockMvc` | 本物のサーバーを起動せずに、リクエストを送るまねをする道具 |
| `perform(get(...))` | GET リクエストを送る |
| `andExpect(...)` | 「こうなっているはず」を確認する。違えばテストは失敗 |
| `status().isOk()` | HTTP の状態コードが 200(成功) |
| `jsonPath("$.message")` | 返ってきた JSON の `message` の値 |

テストは **AAA(Arrange-Act-Assert:準備 → 実行 → 確認)** の順で書きます。このテストは準備が不要なので、実行と確認だけです。

テストを実行します。

```powershell
.\mvnw.cmd test
```

**期待される結果:失敗します。それで正解です。**

```
[ERROR] COMPILATION ERROR :
[ERROR] .../hello/HelloControllerTest.java:[13,13] シンボルを見つけられません
[ERROR]   シンボル: クラス HelloController
...
[INFO] BUILD FAILURE
```

### エラーの読み方

1. `[ERROR]` の **最初の方** を読む(下の方の長い文は Maven の一般的な案内です)
2. `HelloControllerTest.java:[13,13]` は「このファイルの 13 行目の 13 文字目」
3. `シンボルを見つけられません` + `クラス HelloController` は「`HelloController` というクラスが存在しない」

まだ作っていないので、当然です。

---

## Step 5. 本体を書いてテストを通す(Green)

`backend/src/main/java/com/example/reservation/hello/` フォルダを作り、2 つのファイルを作ります。

`HelloResponse.java`

```java
package com.example.reservation.hello;

/** /api/hello が返す JSON の形。record は「値を入れるだけの入れ物」を短く書ける Java の構文。 */
public record HelloResponse(String message) {}
```

`HelloController.java`

```java
package com.example.reservation.hello;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

/** 動作確認用の API。GET /api/hello にアクセスすると挨拶を JSON で返す。 */
@RestController
public class HelloController {

  @GetMapping("/api/hello")
  public HelloResponse hello() {
    return new HelloResponse("Hello, Restaurant Reservation!");
  }
}
```

| 部分 | 意味 |
|---|---|
| `@RestController` | このクラスは API の受付係。戻り値は JSON に変換される |
| `@GetMapping("/api/hello")` | `GET /api/hello` が来たら、このメソッドを実行する |
| `HelloResponse` | `{"message": "..."}` という JSON になる |

```powershell
.\mvnw.cmd test
```

**期待される結果**

```
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

(2 つ目は、最初からあった `BackendApplicationTests`「アプリが起動できるか」のテストです)

---

## Step 6. わざと壊して、失敗の読み方を覚える

`HelloController.java` の文字列を、`"Hello!"` に変えて保存し、テストを実行します。

```powershell
.\mvnw.cmd test
```

**期待される結果**

```
java.lang.AssertionError: JSON path "$.message" expected:<Hello, Restaurant Reservation!> but was:<Hello!>
...
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0
[INFO] BUILD FAILURE
```

- `expected:<...>` = テストが **期待していた値**
- `but was:<...>` = **実際の値**

この 2 つを比べると、何が違うのかが分かります。
確認できたら、**必ず元の `"Hello, Restaurant Reservation!"` に戻して**、もう一度テストが成功することを確かめてください。

---

## Step 7. アプリを起動して、実際にアクセスする

```powershell
.\mvnw.cmd spring-boot:run
```

**期待される結果**:最後に次のような行が出て、**そのまま止まりません**(サーバーが待ち受けている状態です)。

```
... Tomcat started on port 8080 (http) with context path '/'
... Started BackendApplication in 1.3 seconds
```

> **Tomcat** …… Spring Boot に組み込まれている Web サーバー。**localhost** は「自分の PC」を指す名前、**8080** はポート番号です。

**別の PowerShell ウィンドウ** を開いて実行します。

```powershell
curl.exe -i http://localhost:8080/api/hello
```

**期待される結果**

```
HTTP/1.1 200
Content-Type: application/json
...

{"message":"Hello, Restaurant Reservation!"}
```

> `curl` ではなく `curl.exe` と書きます。PowerShell 5.1 では、`curl` は別のコマンドの別名になっているためです。

ブラウザで http://localhost:8080/api/hello を開いても確認できます。

確認したら、サーバーを起動したウィンドウで `Ctrl + C` を押して止めます(「バッチ ジョブを終了しますか?」と聞かれたら `Y`)。

---

## Step 8. コミットする

```powershell
cd ..
```

```powershell
git add backend
```

**重要:CI(Linux)で `mvnw` を実行できるように、「実行してよい」という印を付けます。** Windows ではこの印が自動で付きません。

```powershell
git update-index --chmod=+x backend/mvnw
```

```powershell
git ls-files --stage backend/mvnw
```

**期待される結果**:先頭が `100755` になっています(`100644` のままなら、印が付いていません)。

```
100755 xxxxxxxx 0	backend/mvnw
```

```powershell
git status
```

**期待される結果**:`backend/target/` が **含まれていない** こと(`backend/.gitignore` で除外されます)。

```powershell
git commit -m "feat: Hello API とそのテストを追加"
```

---

## 動作確認

- [ ] `.\mvnw.cmd test` が `Tests run: 2, Failures: 0` で成功する
- [ ] `curl.exe` で JSON が返る
- [ ] Red(失敗)→ Green(成功)の両方を自分の目で見た

---

## よくあるエラーと対処法

### `'.\mvnw.cmd' は認識されません` / `The term '.\mvnw.cmd' is not recognized`

- **原因**:`backend` フォルダに移動していない
- **対処**:`cd backend` してから実行する

### `Error: JAVA_HOME not found in your environment.` / `The JAVA_HOME environment variable is not defined correctly`

- **原因**:`JAVA_HOME` が設定されていない、または間違っている
- **対処**:[0-1 の Step 3](01_tools.md#step-3-java-21-を確認する) で確認する

### `Web server failed to start. Port 8080 was already in use.`

- **読み方**:「8080 番ポートはすでに使われている」
- **原因**:前に起動したサーバーが動いたまま
- **対処**:前のウィンドウで `Ctrl + C` を押して止める

### `package ... does not exist` / `シンボルを見つけられません`

- **原因**:ファイルの置き場所と、先頭の `package` の行が合っていない。または `import` が足りない
- **対処**:`package com.example.reservation.hello;` のファイルは、`.../com/example/reservation/hello/` に置く

### テストが `404` で失敗する

- **原因**:`@GetMapping` のパスの書き間違い。または Controller のパッケージが `com.example.reservation` の外にある
- **対処**:パスとパッケージを確認する

---

## 完了チェックリスト

- [ ] `backend/` にひな形を作った
- [ ] テストを先に書いて、失敗を確認した
- [ ] 本体を書いて、テストを成功させた
- [ ] わざと壊して、失敗メッセージを読んだ
- [ ] API を起動して、`curl.exe` で確認した
- [ ] `mvnw` に実行の印(`100755`)を付けてコミットした

[次:0-5 フロントエンド →](05_frontend.md)
