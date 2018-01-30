検索に使うタグ、mafuyuにおいて非常に重要

## Tag alias
名前のゆらぎを回避するため、primary tag name があり、そこからn個のタグ名に alias をつける
アプリケーション上ではすべて primary tag name で表示する

## Datastore tips
次のような複合インデックスをつくる必要がある。 order by にもインデックスが必要なので。

```
Index(Post, tags, -updated_at)
```

