1. JavaとCLI入りのイメージを作成
```
make image=java,cli
```
2. OSvインスタンスを実行
```
./scripts/run.py -n
```
3. jarファイルをアップロード
ここではカレントディレクトリに置いてあるjs.jarをアップロードする
```
curl -X POST http://192.168.122.89:8000/file/js.jar -Fname=@js.jar
```

4. cmdlineを変更
```
curl -X POST -d cmdline="java.so -jar js.jar" http://192.168.122.89:8000/os/cmdline
```

5. OSvインスタンスを再起動
```
curl -X POST -d cmdline="java.so -jar js.jar" http://192.168.122.89:8000/os/cmdline
```

