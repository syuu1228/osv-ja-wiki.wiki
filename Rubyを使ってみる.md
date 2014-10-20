OSvのビルドが必要です．まずOSvのREADME.mdに記述されてるパッケージをインストールしてください

OSvのレポジトリで
> make image=ruby,ruby-example

を実行してOSvのRubyイメージを作成ください(わりと時間かかります)
あとは
> ./script/run.py -e "/ruby.so /ruby-example/<サンプルスクリプト>"

でサンプルスクリプトを実行可能です
[サンプルスクリプト はここにあるものが使えます．](https://github.com/cloudius-systems/osv-apps/tree/master/ruby-example/sample_codes)