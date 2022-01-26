# Flask (Python フレームワーク)に関する調査

## Flaskの基本情報

### Flask（公式サイト？）
[日本語](https://msiz07-flask-docs-ja.readthedocs.io/ja/latest/)

[Engllih](https://flask.palletsprojects.com/en/2.0.x/)

### 基本の使い方
[最低限の情報まとめ](https://qiita.com/zaburo/items/5091041a5afb2a7dffc8)

[AnacondaでFlaskを導入](https://yukituna.com/812/)

### フォルダ構成
Flask側である程度のフォルダ構成が決まっている．

[参考](https://ai-can-fly.hateblo.jp/entry/flask-directory-structure)

[参考](https://blog.hashihei.com/2020/03/22/gae%E3%81%A7flask%E3%81%AE%E5%9F%BA%E6%9C%AC%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E6%A7%8B%E6%88%90%E3%81%A8%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88%E3%81%AE%E6%B4%BB%E7%94%A8/)

[参考](https://msiz07-flask-docs-ja.readthedocs.io/ja/latest/tutorial/layout.html)

### 特殊なhtml (Jinja2)
通常のhtmlの記述方法も使えるが、Jinja2というテンプレート？の書き方が可能．

簡単な記述ならjavascript等を用いなくても動的に変更できる．

[参考](https://msiz07-flask-docs-ja.readthedocs.io/ja/latest/quickstart.html#rendering-templates)

### ルーティングのモジュール化 (Blue print)
基本的にルーティング（サイトのURLやリクエスト等）は、一つのファイルで管理するが、

機能ごとにファイル分けをしての開発が可能（Blue print）．

[参考](https://msiz07-flask-docs-ja.readthedocs.io/ja/latest/blueprints.html)

### データベースをモジュール化 (SQL Alchemy)
データベースをモデル化して扱える．

データベース構築の際には、MySQLやSqlite等の有名どころが使える．

SQLを直接記述しなくてよい方法としてSQL Alchemyを用いる方法がある．

※SQLインジェクション対策にもなる．

[参考](https://qiita.com/ariku/items/75799665acd09520bed2)

## Flaskでログイン機能を実装
Flask-loginを使って、比較的簡単にログイン機能を実装できる．

[参考](https://www.digitalocean.com/community/tutorials/how-to-add-authentication-to-your-app-with-flask-login-ja)

## Flaskで管理画面を実装
Flask-Adminを使用することで管理者画面を実装することができる.

[参考](https://qiita.com/FPC_COMMUNITY/items/c3bad2c95a577fcc9c9d)

## Flaskの拡張機能
上述のFlask-loginやFlask-Adminは拡張機能といい、通常のFlaskにはついていない機能を作りたいときに拡張としていれるものである.

いろんな種類があり、入れることで様々な機能が実装できるが、入れすぎると動作が重くなるので注意.

[参考](https://guild-f.com/2021/07/15/flask%E3%81%AE%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E6%A9%9F%E8%83%BD%E3%81%A7%E3%81%A7%E3%81%8D%E3%81%AA%E3%81%84%E6%A9%9F%E8%83%BD%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B%E3%81%A8%E3%81%8D/)
## 本番環境にデプロイ
ローカルではFlaskだけで動くが、本番環境（用意させるサーバー）では色々設定が必要となってくる．

[参考](https://msiz07-flask-docs-ja.readthedocs.io/ja/latest/tutorial/deploy.html)

[参考](https://serip39.hatenablog.com/entry/2020/07/06/070000)