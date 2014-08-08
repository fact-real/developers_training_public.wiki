## DB設計ツール

以下のテーブルを各ツールを用いて設計してもらいます。

■ユーザー情報

日本語名|カラム名|型
---|---|---
ユーザーID|user_id|INT
姓|last_name|TEXT
名|first_name|TEXT
メールアドレス|email|varchar(255)
都道府県ID|pref_id|INT
登録日時|created_at|datetime
更新日時|updated_at|timestamp

■都道府県情報
 
日本語名|カラム名|型
---|---|---
都道府県ID|pref_id|INT
都道府県名|pref_name|TEXT

--

## MySQL Workbench

### ■目的

MySQL Workbench を用いてDB設計、SQL化を学びます。

### ■課題1

公式サイトからMySQL Workbenchをインストールして下さい。

### ■課題2

MySQL Workbenchを使って課題のテーブルを持つDBを構築して下さい。    
構築する際には正規化、外部キー制約など考慮して構築して下さい。  
構築し終えたらSQL化しIssueのコメントに記載して下さい。