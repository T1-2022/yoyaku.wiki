# Flask (Python フレームワーク)に関する調査

## Flaskの基本情報

### Flask（公式サイト？）
[日本語](https://msiz07-flask-docs-ja.readthedocs.io/ja/latest/)

[Engllih](https://flask.palletsprojects.com/en/2.0.x/)

### 基本の使い方
[最低限の情報まとめ](https://qiita.com/zaburo/items/5091041a5afb2a7dffc8)

### フォルダ構成
Flask側である程度のフォルダ構成が決まっている．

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

SQLを直接記述しなくてよい方法としてSQL Alchemyを用いる方法がある．

※SQLインジェクション対策にもなる．

[参考](https://qiita.com/ariku/items/75799665acd09520bed2)

## Flaskでログイン機能を実装
Flask-loginを使って、比較的簡単にログイン機能を実装できる．

[参考](https://www.digitalocean.com/community/tutorials/how-to-add-authentication-to-your-app-with-flask-login-ja)