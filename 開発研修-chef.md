Chefについては[公式ドキュメント](https://learnchef.opscode.com/)や[GitHub](https://github.com/opscode-cookbooks)を参考にして下さい。

--

### ■Chefを理解する

#### 目的

Chefとはどういう仕組かを理解してもらいます。

#### 課題

- Chefとはどんなツールか調べて下さい。
- Chefの以下ツール群について調べて下さい。
 - chef-server
 - chef-client
 - chef-solo
 - knife
- Chefの以下構成要素について役割を調べて下さい。
 - Cookbook
 - Recipe
 - Resource
 - Template
 - Attribute
 - File
 - Role
 - Node
 - run_list

調べた結果はissueに記述して下さい。

--

### ■インストール

#### 課題

[公式ドキュメント](https://learnchef.opscode.com/)を参考にしChefをインストールして下さい。 
※インストール前にRubyのバージョンを確認すること 
対応が終わったらインストールログをissueに記述して下さい。

--

### ■Hello Chef!

#### 目的

Chefを用いてログを出力します。

#### 課題

`Hello Chef!`とログを出力するRecipeを作成し、`chef-solo`コマンドを起動して実際に出力して下さい。

- knifeの設定
- `knife`コマンドでリポジトリを作成
- `knife`コマンドでCookbookを作成
- `solo.rb`でパスを設定
- Recipeを編集
- chef-solo用のNodeとrun_listを作成