## Sassを理解する
### ■目的
CSSメタ言語「Sass」を利用する際に必要な基礎知識を習得します。

### ■課題1
下記用語について調査し、issueに記述してください。
 - Sassとは
 - CSSと比較して、Sassを使うメリット
 - import
 - partial
 - Sassで使える記法(2つ)とそれぞれの特徴
 - Sass特殊文字
    - `&`
    - `%`
    - `#{}`

### ■課題2
Sassで使える制御構文(4つ)について調査し、issueに記述してください。

## Sassをインストールする

### ■目的
Sassの開発環境を整えます。

### ■課題
現在使用している開発環境にて次の作業を行ってください。
- Rubyが入っているか確認
- Sassのインストール
- バージョン確認

使用したコマンドとバージョン確認の結果をissueに記述してください。

## mixinとextendを使う
### ■目的
Sassで保守性の高いスタイルシートを書く方法としてmixin, extendを学びます。
### ■課題1
次の用語について調べて下さい。
- mixin
- extend

### ■課題2
下記の内容のHTMLファイルを作成してください。
```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <title>Sass Training1</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <h1>課題2-1</h1>
  <div class="circle"></div>
  <h1>課題2-2</h1>
  <button type="button" class="default">Default</button>
  <button type="button" class="primary">Primary</button>
  <button type="button" class="success">Success</button>
  <button type="button" class="info">Info</button>
  <button type="button" class="warning">Warning</button>
  <button type="button" class="danger">Danger</button>
</body>
</html>
```
課題2はHTMLファイルと同じディレクトリにscssファイルを作成し、同ディレクトリにcssを出力して進めて下さい。  
sassコマンドでscssファイルの変更を監視させると便利です。(コマンドは調査してみて下さい)

#### 課題2-1
任意の大きさの正円を描いて下さい。この時mixinを使い、ベンダープレフィクスを付記して下さい。  
(ベンダープレフィクスの意味は時間のある時に調べてみて下さい)  
例) コンパイル後のCSSがこのようになればOKです
```css
.circle {
  -webkit-border-radius: 25px; //値は任意
  -moz-border-radius: 25px;
  -ms-border-radius: 25px;
  -o-border-radius: 25px;
  border-radius: 25px;
}
```
####課題2-2
extendを使い、6個のボタンそれぞれに見本の通り色を付けて下さい。  
尚、ボタンは1pxの線で囲まれており、3pxの角丸が付いています。  
(課題2-1で作成したmixinを使っても構いません)  
見本: http://gyazo.x64.fact/data/f705988cd136dd9a62a7c41568f999e6.png

## Sassを用いたレイアウト

### ■目的
Sassを使い、レイアウトについて学びます。
### ■課題
CSS研修第4回で作成したレイアウトをSassで書き直してください。(PRにはscssファイルとコンパイルしたcssファイルを含めて下さい)
#### Sass化のポイント
- 子孫要素にスタイルを適用するときはネストにする
- 下記に当てはまる部分はmixin化する
  - clearfix
  - css hack
  - ベンダープレフィクスが必要なプロパティ
  - その他繰り返しになっているスタイル
- 余白の数値や色は変数で持つようにする