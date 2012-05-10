# 機能概要

ぼくのかんがえたさいきょうのちゃっとしすてむ

# 通信の実装

socket.ioを使う

# 認証

うんたらかんたら

# クライアントが発行する（サーバが受ける）イベント

## user message

## token login

## join tag

# サーバが発行する（クライアントが受ける）イベント

## nicknames

## announcement

## token login

## join tag

## user message

# ユーザーオブジェクト (user)

## user_key
## nickname
## profile_image_url
## token

# 投稿オブジェクト (post)

## id
## text
## nickname
## user_key
## tags
## created_at_ms
## profile_image_url

# タグの仕様

post.text内で下記の正規表現で表される文字列はタグとして取り扱う

## 正規表現
 /(^| )#[\w]+( |$)/mg

\wはマルチバイト文字含む。


やっぱり基本含めたくない。当初の[A-Z0-9]がいいなあ by makamaka

## text内に含められるタグの最大数

* 10?

## 一つのタグの最大字数

* 40?
* マルチバイト文字の扱い？

## 検索時の動作

前方一致
