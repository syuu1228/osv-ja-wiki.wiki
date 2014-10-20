実行するプログラムのパスとその引数を書くところだが、同時にカーネル引数も記述出来る。

### 主なカーネル引数
* nomount: ファイルシステムをマウントしない
* verbose: カーネルメッセージを沢山表示
* console: コンソール出力先(vga|serial|both)の切り替え
* env: 環境変数の設定
* cwd: カレントディレクトリの設定
* ip,defaultgw,nameserver: DHCPを用いないIP設定