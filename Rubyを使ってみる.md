OSvのビルドが必要になります．
まずはこちらを参考にしてください：

[とりあえず試す](https://github.com/syuu1228/osv-ja-wiki/wiki/とりあえず試す)

OSvのレポジトリで
````
make image=ruby,ruby-example
````

を実行してOSvのRubyイメージを作成ください(わりと時間かかります)
あとは
````
./scripts/run.py -e "/ruby.so /ruby-example/<サンプルスクリプト>"
````

でサンプルスクリプトを実行可能です

[サンプルスクリプト はここにあるものが使えます．](https://github.com/cloudius-systems/osv-apps/tree/master/ruby-example/sample_codes)

ビルドの時にこのsample_codesディレクトリに任意のRubyスクリプトを配置しておく事で，OSv上で実行できると思います．

irbを実行する時は、
````
./scripts/run.py -e "/ruby.so /irb"
````
で実行出来ます。

もしRubyスクリプトがなんらかのエラーで動かなかった場合は，[@kotatsu_mi](http://twitter.com/kotatsu_mi) まで