## 急ぎで実装するもの
* 各種Autopager機能 (uzulla
* デザイン…
* 名称…

## 実装するもの
* TwitterなどへのRetweet的機能 (uzulla
* Togetter的なまとめ機能 (uzulla
* 発言のキーワード検索(ichigotake

## 実装したら面白いかなあ…
* Ustream連携 

## 今後必須で実装する予定のもの
* セキュアなセッション管理（uzulla）
> 現状のTokenを用いたAutologinは、永続Cookieの問題がある。しかしtokenを更新すると、ブラウザ間での同時ログインがつかえなくなる。セキュアなセッションシステムを実装する。
> multi-sessoin機能がついたのでとりあえずok?

## 直していきたい物
* APIクラス、Authクラスからのbuild_psgi_endpointの分離（PocketIO依存→twiggy依存→plackベースなのでまあ構わないのかもしれないけど、機能的にはそれ用のUtilモジュールに任せる）
* テストファイルの整理（グチャグチャなのでサブディレクトリ切る）
* ui側テスト（seleniumとか？）