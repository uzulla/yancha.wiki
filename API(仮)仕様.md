# yancha API(仮)仕様

## Login(トークンの取得)

```
GET: /login?nick=yancha_boy&token_only=1
87720937dfd30d0511c44f165e801e99c2fa69b41c665ba55bd8d23cd9c9c76a
```

<table>
  <tr>
    <th nowrap>*必須</th>
    <th nowrap>値</th>
    <th nowrap>説明</th>
    <th nowrap>備考</th>
  </tr>
  <tr>
    <td>*</td>
    <td>nick</td>
    <td>ログイン時のニックネーム</td>
    <td></td>
  </tr>
  <tr>
    <td>*</td>
    <td>token_only</td>
    <td>トークンのみを取得します</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>callback_url</td>
    <td>ログイン時のコールバックURLを指定します。コールバックのクエリーにはトークンが付与されています</td>
    <td></td>
  </tr>
</table>

## Post API

発言を投稿するAPI

クライアントは事前にログインしてtokenを取得している必要があります

```
POST: /api/post
text=ohayou&token=87720937dfd30d0511c44f165e801e99c2fa69b41c665ba55bd8d23cd9c9c76a
```

<table>
  <tr>
    <th nowrap>*必須</th>
    <th nowrap>値</th>
    <th nowrap>説明</th>
    <th nowrap>備考</th>
  </tr>
  <tr>
    <td>*</td>
    <td>token</td>
    <td>ログイン時に取得したトークンを指定します</td>
    <td></td>
  </tr>
  <tr>
    <td>*</td>
    <td>message</td>
    <td>投稿するメッセージを指定します</td>
    <td>タグを指定する場合はmessageの中に含めて指定</td>
  </tr>
</table>

## Search API

発言ログを取得するAPI


```
GET: /api/search?keyword=Hello
[{"created_at_ms":"137067463912417","nickname":"ichigotake","profile_image_url":"http://a0.twimg.com/profile_images/3191665942/7f8b0c7b06522c4b2540a6816e10544c_normal.png","user_key":"twitter:150657117","tags":["PUBLIC"],"created_at_datetime":"2013-06-08 15:57:19","plusplus":"0","text":" Hello Yancha1 #PUBLIC","profile_url":"https://twitter.com/#!/ichigotake","id":"447"}]
```

<table>
  <tr>
    <th nowrap>値</th>
    <th nowrap>説明</th>
    <th nowrap>デフォルト値</th>
    <th nowrap>備考</th>
  </tr>
  <tr>
    <td>id</td>
    <td>指定の発言IDを抽出します</td>
    <td></td>
    <td>カンマ区切りで複数指定可</td>
  </tr>
  <tr>
    <td>tag</td>
    <td>指定のタグが含まれる発言を抽出します</td>
    <td></td>
    <td>カンマ区切りで複数指定可。複数指定した場合はAND検索</td>
  </tr>
  <tr>
    <td>keyword</td>
    <td>キーワードが含まれる発言を抽出します</td>
    <td></td>
    <td>スペースもしくはカンマ区切りでAND検索</td>
  </tr>
  <tr>
    <td>newer</td>
    <td>より新しい発言を指定件数取得します</td>
    <td></td>
    <td>olderとの同時指定不可</td>
  </tr>
  <tr>
    <td>older</td>
    <td>より過去の発言を指定件数取得します</td>
    <td></td>
    <td>newerとの同時指定不可</td>
  </tr>
  <tr>
    <td>time</td>
    <td>UNIXタイムスタンプで発言の時間範囲を指定します</td>
    <td></td>
    <td>カンマ区切りの第1フィールド以上第2フィールド未満の発言を抽出</td>
  </tr>
  <tr>
    <td>older_than_id</td>
    <td>指定したPost未満のポストを取得できます。Offsetは無視されます。</td>
    <td></td>
    <td>ページング処理に利用されています。</td>
  </tr>
  <tr>
    <td>limit</td>
    <td>取得件数の上限を指定します</td>
    <td>20</td>
    <td>カンマ区切りの第2フィールドに *offset* を指定可能</td>
  </tr>
  <tr>
    <td>order</td>
    <td>ソート順を指定します。カンマ区切りで複数指定可能</td>
    <td></td>
    <td>フィールド名の先頭に-(ハイフン)をつけると降順になります<br>例) -created_at_ms,text</td>
  </tr>
  <tr>
    <td>format</td>
    <td>返すデータのフォーマットを指定します</td>
    <td>json</td>
    <td>"json" or "text"</td>
  </tr>
</table>