## JavaScript/jQueryを理解する

### ■目的

JavaScript、jQueryについて理解してもらいます。

### ■課題

以下について調べて下さい。

- JavaScriptとは
- jQueryとは
- JavaScriptとjQueryの違い
- オブジェクトとは

　
## Hello World!

### ■目的

jQueryで簡単なプログラムを書いてみます。

### ■課題

以下のソースを基にHTMLファイルを作成して下さい。

```html:index.html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
<script type="text/javascript" src="http://code.jquery.com/jquery-2.1.0.min.js"></script>
</head>
<body>

<!-- header -->
<header>
  <h1>jQueryサンプル</h1>
</header>

<!-- content -->
<article>
  <p id="msg">サンプルです。</p>
</article>

<!-- footer -->
<footer>
  Copyright 2014
</footer>

</body>
</html>
```

作成したHTMLファイルをブラウザで開いた時に`Hello World!`とアラートが表示されるようにして下さい。  
その際、以下の事を考慮、調べて実装して下さい。

- 出力する文字列を変数に格納
 - 変数や型が何か分からなければ調べて下さい
- 文字列をアラートで表示

　
## 関数を作る

### ■目的

JavaScriptでの関数の作り方について学びます。

### ■課題1

以下について調べて下さい。

- ユーザー定義関数
- 即時関数
- 無名関数
- スコープ

### ■課題2

前回課題で作成したアラート表示処理を、以下を満たすユーザー定義関数を定義して実行して下さい。  

- 引数に文字列を指定
- ローカル変数に文字列を格納
- ローカル変数をアラートで出力

### ■課題3

前回課題で作成したアラート表示処理を、即時関数で定義して実行して下さい。
　
## DOM操作

### ■目的

jQueryでのDOM操作について学びます。

### ■課題

jQueryのDOM操作を用いて、以下の要素を追加するコードをHTMLファイルに追記しブラウザで表示させて下さい。

- `<header>`のフォントサイズを30pxに変更
- `<p id="msg">`の次に`<p class="sample">サンプル2です。</p>`というタグを追加
- `<footer>`のコピーライトの年数を2013に置換

　
## イベント操作

### ■目的

jQueryでのイベント操作について学びます。

### ■課題1

jQueryでのイベントの種類を5つ程度あげてください。

### ■課題2

jQueryのクリックイベントとDOM操作を用いて文字の変更をして下さい。

- `<p id="msg">サンプルです。</p>`をクリック
- クリックしたら`サンプルです。`が`テストです。`に変更するようにDOM操作をする

### ■課題2

jQueryのホバーイベントとDOM操作を用いて背景色の変更をして下さい。

- `<p class="sample">サンプル2です。</p>`(jQueryで追加しているDOM)にマウスをホバー
- ホバーしている間は該当DOMの背景色を変更する(背景色は任意)

　
## 条件分岐

### ■目的

jQueryでの条件分岐の書き方について学びます。

### ■課題

以下の要素をHTMLファイルの`<article>`タグ内に追加して下さい。

```
<form action="#" method="get">
  <input type="text" name="val"><input type="submit" value="送信">
</form>
```

送信を押したら、テキストフィールドの値によってアラートを表示する条件分岐を実装して下さい。

- 入力した値が空だったら`入力して下さい`とアラート表示
- 入力した値が数字だったら`数字です`とアラート表示
- 入力した値が上記以外だったら`数字以外です`とアラート表示

　

## ajax通信

### ■目的

jQueryでのAPIやajax通信について学びます。

### ■課題1

以下について調べて下さい。

- JSON
- XML
- API

### ■課題2

事前に以下の値のjSONファイルを作成し公開領域に設置して下さい。

| id | name   | kana |
|----|--------|------|
| 1  | Java   | ジャバ |
| 2  | Ruby   | ルビー |
| 3  | Python | パイソン |
| 4  | Perl   | パール |
| 5  | PHP    | ピーエイチピー |

jQueryのajax通信を用いてJSONファイルを読み込み、その内容をHTMLで表形式で出力して下さい。  
また、ページ下部に「もっと見る」ボタンを設置し、ボタンが押されたら再度上記処理を実行するようにイベント処理をして下さい。