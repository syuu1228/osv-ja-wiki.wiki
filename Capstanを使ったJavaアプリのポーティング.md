````
git clone https://github.com/cloudius-systems/capstan-example-java
````

mvnでアプリをビルドするようにpom.xmlを編集（jarファイルを直接デプロイするなら必要無し）

Capstanfileを開き、files:にjarファイルなどのデプロイするファイルを列挙

ビルドを行わないならbuild:からコマンドを削除

cmdlineに正しいjarファイル名を指定

````
capstan build # VMイメージの作成
capstan run # VMイメージの実行
````

何か動いたら[@syuu1228](https://twitter.com/syuu1228)まで送って下さい。
