Rubyについては必ず公式ドキュメントを参考にしてください

* http://www.ruby-lang.org/ja/documentation/

## Rubyのインストール
### 目的

* 自力でrubyのインストールができる
* rvmやrbenvを利用して複数のバージョンのRubyを扱えるようになる

### 課題

#### rvm, rbenvのどちらかをインストールしてください
* rvm, rbenvについてしらべてください
* rvm, rbenvどちらを使うかは自由です

#### rubyのインストールしてください
* 1.9.3と2.0.0をインストールしてください (それぞれ最新版を入れてください)
* インストールできたら`hello world`を出力してください
 * irb、helloworld.rbでもどちらでも大丈夫です
 * `hello world`の実行結果を書いてください

#### gemのインストールしてください
* それぞれのRubyのgemコマンドからpryとawesome_printをインストールしてください
 * rubyのバージョンごとにgemがインストールされることに注意してください

##### メンターの方へ

* それぞれのrubyバージョンにpryとawesome_printがインストールされていることを確認してください

## Rubyの文法

### 目的

* 基本的なRubyの文法を理解し、困ったときにはドキュメントが調べられる

#### 諸注意
* 基本的にirb上で行なってください
* [Rubyのドキュメント](http://www.ruby-lang.org/ja/documentation/) は困ったときに参照できるようにしておきましょう

#### 事前知識

* リテラルについてひと通り読んでおくといいでしょう
 * http://doc.ruby-lang.org/ja/1.9.3/doc/spec=2fliteral.html

### 課題

#### 文字列操作

* 文字列連結
 * helloとworldを連結して`hello world`にする
* 文字列を置き換える
 * `write`を`written`にする
* `puts`, `print`の違いを記述してください
* URI
 * %E3%83%AA%E3%83%BC%E3%83%80%E3%83%96%E3%83%AB%E3%82%B3%E3%83%BC%E3%83%89 をヒューマンリーダブルな文字列にしてください
 * http://doc.ruby-lang.org/ja/1.9.3/library/uri.html

#### 配列, 繰り返し
* 1から10までの配列をつくる
* 配列に追加する
* 配列から値を順番に取り出す
* 1から10の配列中身を全部足してください
 * Enumelableはよく使うので覚えておくといいでしょう
 * http://doc.ruby-lang.org/ja/1.9.3/class/Enumerable.html


##### メンターの方へ

* for, eachの違いを説明してください
* 1から10の合計を求めるときにinjectを使って求めて、Enumelableの存在を説明してください

#### ハッシュ
* 少し複雑なハッシュになることもあるので、`hash.rb`ファイル等のファイルを生成してそこにプログラムを書いてもOKです
* たまたまPerfumeの方々にご登場いただいていますが、ニックネーム、本名、誕生日は自由に変えていただいて大丈夫です

##### 課題1: 以下のPHPの連想配列をRubyのHashで表してください

``` php
<?php
array(
    "users" => array(
        "nocchi",
        "kashiyuka",
        "a~chan"
    )
)
```

##### 課題2: 以下のphpの連想配列をRubyのHashで表してください

PHPではキャメルケースですが、Rubyではスネークケースなことに注意してください

``` php
<?php
array(
    "a~chan" => array(
        "realName" => "西脇綾香",
        "birthday" => "1989/2/15"
    ),
    "kashiyuka" => array(
        "realName" => "樫野有香",
        "birthday" => "1988/12/23"
    ),
    "nocchi" => array(
        "realName" => "大本彩乃",
        "birthday" => "1988/9/20"
    )
)
```

##### 課題3: 課題2で作成した`birthday`を`Date(DateTime)`クラスを使って表現してみてください
* 課題を始める前にひと通り読むこと
* http://doc.ruby-lang.org/ja/1.9.3/library/date.html

##### 課題4 課題3で作成したHashから`birthday`を取り出し、それぞれの曜日を求めてください
