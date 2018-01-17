Welcome to the mafuyu wiki!

## mafuyu の機能

- post の crud ができる簡易DB
- ユーザー登録もできる
- 複数の post をまとめた list をつくれる
- JSON API server
- （できれば） gRPC も
- （できれば） gcp (appengine + cloud datastore) で動かす予定だが、gcp以外に差し替えもできるように外側は interface にしておく

## Post interface
外部バイナリへの参照はすべて url とする

- id
- metadata
  - title
  - tags
  - user id
- thumbnail
- pages

## avoid lock-in
gcpの特定サービス依存にしないように、切替可能にする
appengine 部分はむずかしそう
datastore は共通 repository interface をつくればいける