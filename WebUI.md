* Capstanの場合
デフォルトでイメージに含まれている。

* 自分でビルドする場合
make引数のimage=にアプリケーションに加えてhttpserverを含める。
cassandraのイメージを作る場合は以下のようになる：
```
$ make image=cassandra,httpserver
```

* ブラウザで接続
OSvインスタンスの8000番ポートへアクセスするとWebUIを見ることが出来る。