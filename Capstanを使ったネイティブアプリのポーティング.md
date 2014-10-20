````
git clone https://github.com/dmarti/http-server.git
````

やり方はだいたい[Javaアプリのポーティング](https://github.com/syuu1228/osv-ja-wiki/wiki/Java%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%83%9D%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0)と同様です。

但し、アプリケーションを-fPIC -sharedでビルドする必要があります。

また、アプリケーションによっては[Problems you may run into](https://github.com/cloudius-systems/osv/wiki/Porting-native-applications-to-OSv)の所に書いてあるようなエラーに遭う可能性があります。

何か動いたら[@syuu1228](https://twitter.com/syuu1228)まで送って下さい。
動かなくて解決法がわからない場合も気軽にご相談下さい。