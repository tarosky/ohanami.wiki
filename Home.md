## ohanamiがどう動くべきか？

> php /usr/local/bin/wp-cli.phar plugin list --fomat=json > plugins.json

さくらのレンタルサーバーでは、上記のコマンドでプラグインの情報を書き出せる

| 取得したいもの | 取得方法 |
| ----------- | ------- |
| さくらのユーザー名 | whoami |
| サイトのURL | wp home get |
| マルチサイト | wp site list |

上記の情報を組み合わせて外部に送信する。

### 実装すべき詳細

1. `~/www` をスキャンしてWordPressを探す（ `wp-config.php` があるか？）
2. 見つけたWordPressに移動し、wp-cliを実行
    - JSONに保存する
    - マルチサイトかどうか
    - WordPressのバージョンも保存する
4. そのJSONを投げる（エンドポイント未定）
5. Google Cloud Run（AWSでいうAWS Lambda）で受け取って保存する（どこに）


### 実装で注意したいこと

#### ワンライナーでの実装

各レンタルサーバーにアップデート＆メンテナンス作業をしてまりたくない。

[fumikito/wp-readme](https://github.com/fumikito/wp-readme) 方式のダウンロードして即実行。

```bash
curl -L https://raw.githubusercontent.com/fumikito/wp-readme/master/wp-readme.php | php
```

上記のようなワンライナーを用意して、cronとして実行してもらう。アップデート＆メンテナンスは不要。

#### さくらのレンタルサーバーでの注意点

WordPressとWP-CLIが動作するPHPバージョンが違う。

* WordPressは、さくらの管理画面で設定したPHPバージョンになる
* WP-CLIは、7.4で固定
* PHP CLIのバージョンはさくらの管理画面で設定したPHPバージョンになる
    * → phpコマンドでWP-CLIを実行すれば解決

```bash
php /usr/local/bin/wp-cli.phar [ここにコマンド]
```
