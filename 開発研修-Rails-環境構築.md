# Rails 環境構築

## 前提知識
- git
- github
- ruby

## 事前準備
- 自分のGithubのアカウントにRails研修用のパブリックなリポジトリを作成してください
- レビュー者をCollaboratorに追加してください

## 概要
Railsの環境構築について学びます。

## 目的
Railsの開発環境を作れるようになる。 bundlerなどの、Ruby開発に必要な知識を身に着ける。

## キーワード
- bundler
- Gemfile
- Gemfile.lock
- Rails

## 課題
### 課題1
- キーワードについて調べてください。
- `ruby 環境構築`研修でインストールした最新バージョンのrubyに`bundler`をインストールしてください

### 課題2
- Rails研修用のディレクトリに移動し、`bundle init`を実行してください
- `Gemfile`の`gem "rails"`のコメントアウトを外し、`bundle install --path .bundle`を実行してください
 - `bundle install`時に`path`を指定する理由を調べてください

### 課題3
- Rails研修用のディレクトリで`bundle exec rails new .`を実行してください
 - `rails new .`の前に`bundle exec`を記述する理由を調べてください
 - `rails new .`が何をするコマンドなのか調べてください
- メンターにRailsのバージョンを共有してください

### 課題4
- コマンドでrailsサーバーを起動し、アクセスできる状態にしてください
 - アクセスできるurlをメンターに共有してください

[参考](http://railsdoc.com/rails)