Fedora 20じゃないとトラブる可能性が高いです。
[Fedora 20のchrootイメージ](https://github.com/syuu1228/fedora-chroot-osv)を配布しているのでこちらを使う事をオススメします。

使い方はUsageに書いてある通りで、何か足りないパッケージが生じた時は適時yum install <package>で足して下さい。

どうしてもFedora使いたくない人は、OSvのビルド周りをお使いのディストリにあわせて修正して[パッチをosv-dev MLへ投稿して下さい。](https://groups.google.com/forum/#!forum/osv-dev)。