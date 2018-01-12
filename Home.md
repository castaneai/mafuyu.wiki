Welcome to the mafuyu wiki!

## mafuyu の機能

- post の crud ができる簡易DB
- ユーザー登録もできる
- 複数の post をまとめた list をつくれる
- JSON API server
- （できれば） gRPC も

## Post interface
外部バイナリへの参照はすべて url とする

- id
- metadata
  - title
  - tags
  - user id
- thumbnail
- pages

