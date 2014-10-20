#### VMwareイメージのビルド
````
make image=<app>
scripts/gen-vmx.sh
make osv.vmdk
````

#### VMwareイメージの起動
````
vmware build/release/osv.vmx
````