ビルド時に使われるスクリプトだが、ビルド済みディスクイメージのcmdlineを編集するのにも使える。

````
./scripts/imgedit.py getargs ./build/release/usr.img # cmdlineの取得
./scripts/imgedit.py setargs ./build/release/usr.img \
"/ruby.so hoge.rb" # cmdlineの変更
````