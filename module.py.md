他のモジュールへの依存性とOSv起動時に実行するコマンドラインを指定する。

````
api.require('ruby')
````
はrubyモジュールに依存していることを示す。

````
default = api.run(cmdline="/ruby.so hoge.rb")
````
はOSv起動時に/ruby.so hoge.rbが実行すると指定している。