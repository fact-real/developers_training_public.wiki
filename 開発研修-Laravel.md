**[WIP]**

Laravelは最近トレンドになっているPHPのフレームワークです。  
ここではLaravelを触るのを通じてフレームワークについて学びます。  
Laravelを調べる時は公式サイトなどを活用して下さい。  

- [公式サイト](http://laravel.com/)
- [日本語ドキュメント](http://laravel4.kore1server.com/docs)
- [魔法少女Laravel(Laravelについての発表資料)](http://www.slideshare.net/KenichiMukai/php-study68)

なお、研修ではLaravel4.x系を使います。Laravel3.x系とは挙動が異なるため、調べる際には注意して下さい。

　

## インストールと設定

### ■概要

- プロジェクト作成を行う
- ブラウザ確認まで
- http://laravel4.kore1server.com/docs/installation

### ■タスク

- 事前にApacheのVH切っておく
- Laravel、Composerインストーラーは事前に設定済み

　

## routingとview作成

### ■概要

- routingとviewを作成
- viewはとりあえず素のHTML
- HTMLで作成したフォーム画面を取り込んでもらう
- フォーム画面以降はPOST
- http://laravel4.kore1server.com/docs/routing

　

## テンプレートエンジンのbladeを使う

### ■概要

- viewをHTMLからbladeに変更
- routingでアサインした値を表示する
- この流れで入力した値を復帰する処理も書く
- http://laravel4.kore1server.com/docs/requests
- http://laravel4.kore1server.com/docs/responses

　

## Controller作成

### ■概要

- Controllerを作成
- routingをControllerに対応
- routingで書いたアサインなどを全てControllerに集約
- http://laravel4.kore1server.com/docs/controllers

　

## DB接続、登録、取得

### ■概要

- DB接続を行う
- 登録する際にはトランザクション処理をする
- クエリビルダーを利用する
- http://laravel4.kore1server.com/docs/database

　

## エラー、セキュリティチェック

### ■概要

- フォームのエラーチェック
- CSRF対策