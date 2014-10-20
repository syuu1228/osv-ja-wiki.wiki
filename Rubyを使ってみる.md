OSvのビルドが必要になります．
まずはこちらを参考にしてください [とりあえず試す](https://github.com/syuu1228/osv-ja-wiki/wiki/とりあえず試す)

OSvのレポジトリで
> make image=ruby,ruby-example

を実行してOSvのRubyイメージを作成ください(わりと時間かかります)
あとは
> ./script/run.py -e "/ruby.so /ruby-example/<サンプルスクリプト>"

でサンプルスクリプトを実行可能です
[サンプルスクリプト はここにあるものが使えます．](https://github.com/cloudius-systems/osv-apps/tree/master/ruby-example/sample_codes)