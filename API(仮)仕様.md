# yancha API()仕様

現在実装されているもののみを記載。

各APIのエンドポイントへパラメータを付けてHTTPリクエストを送ることで

を示しているが、config.plにてAPIのエンドポイントの設定ができる。

このページで示しているエンドポイントはデフォルト値。

## Search API

発言ログを取得できるAPI.

APIエンドポイント: /api/search

[APIリクエストサンプル](https://gist.github.com/2440738)

### Search APIで指定可能なパラメータ

yanchaサーバーに保存されている発言を取得するAPI。

各パラメータに指定が無い場合は、デフォルトのものが適用される

* 取得する件数を指定する

最新の発言の$offset件目から$limit件の発言を取得する

** 書式

limit=$limit

limit=$limit,$offset

デフォルト:$offset = 0, $limit = 20


* 特定の発言のみを取得する

発言IDをカンマ区切りで指定して、該当の発言リストを取得する

** 書式

id=$id

id=$id1,$id2,$id3....

デフォルト:なし


* 時間の範囲を指定する

$from_timeから$to_timeの範囲にある発言を取得する

$to_timeの指定がない場合は$from_timeからの全ての発言を取得する。

** 書式

取得する発言の投稿時間の範囲をエポックタイムで指定する。

time=$from_time

time=$from_time,$to_time

デフォルト:なし

* 特定のタグのみを抽出する

取得する発言を指定したタグのみに絞り込む

** 書式

tag=$tag

デフォルト: $tag=public

* 取得するデータ形式を指定する

発言リストのデータ形式を指定する。

** 書式

t=$format

** 指定可能な形式 

*** text

*** json

デフォルト：json

## Post API

yanchaサーバーへ発言をポストするためのAPI。

エンドポイント: /api/post

[APIリクエストサンプル](https://gist.github.com/2857485)


クライアントは、事前にログインしてtokenを取得している必要がある。

6/2時点ではtokenを事前に取得する仕組みはないので、現在Post APIを利用できるのはサーバー上に設置されているクライアントのみ。

今後、サーバー外からのクライアントからもtokenを発行できるようにする予定。

### 発言に必要なパラメータ

ログイン済みユーザーのtokenと発言内容をPost APIのエンドポイントへ送信する。

* token=$token

* message=$text

