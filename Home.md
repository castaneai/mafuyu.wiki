Welcome to the mafuyu wiki!

## mafuyu の機能

- post の crud ができる簡易DB
- ユーザー登録もできる
- 複数の post をまとめた list をつくれる
- JSON API server
- （できれば） gRPC も
- （できれば） gcp (appengine + cloud datastore) で動かす予定だが、gcp以外に差し替えもできるように外側は interface にしておく

## 検索の種類

- tag search: タグが一致するもののみを検索
- full-text search: text annotation の全文検索

## Post
外部バイナリへの参照はすべて url とする

- id (auto generated)
- metadata
  - title
  - tags
  - created at
  - updated at
- thumbnail_url
- pages
- source

## Page

- content_url: 画像などのリソースのurl
- textAnnotations: 文字認識 (cloud vision api)

## Source

- id: 重複しているか判定するための id
- title
- url

## Tag alias
`primary_tag_name => [alias tags, ...]` をdbに保存しておいて、primary tag に置き換える

## avoid lock-in
gcpの特定サービス依存にしないように、切替可能にする
appengine 部分はむずかしそう
datastore は共通 repository interface をつくればいける