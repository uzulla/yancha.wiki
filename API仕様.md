# Yairc API仕様

現在実装されているもののみを記載。

未来構想など未定


## 概要

/apiにHTTPリクエストを送ると発言ログを取得できる。

[APIリクエストサンプル](https://gist.github.com/2440738)

## 指定可能なパラメータ
APIにリクエストを送る際にパラメータをつける事によって、発言件数を指定したり検索範囲の指定ができる。

リクエストメソッド: GET もしくは POST

各パラメータに指定が無い場合は、'デフォルト'のものが適用される

### 取得する件数を指定する
limit=$limit

limit=$limit,$offset


デフォルト:$offset = 0

デフォルト:$limit = 20



### 特定の発言のみを取得する
id=$id

id=$id1,$id2,$id3....



### 条件に当てはまる発言のみを抜き出す
filter=$filter

現在指定できるものは以下のとおり

* url
URLが含まれる発言のみを取得する



### 時間の範囲を指定する
time=$from_time

time=$from_time,$to_time



### 特定のタグのみを抽出する
tag=$tag


### 取得するデータ形式を指定する
t=$format

* text
* json

デフォルト：json