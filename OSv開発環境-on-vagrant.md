vagrantは標準でVirtualBoxを使うけど、VirtualBoxの上では/dev/kvmが有効にならずKVMが使えずにQEMUになってしまって遅いので[ボツにして眠らせてるプロジェクト](https://github.com/syuu1228/vagrant-osv-dev)がある。
一応遅いけど動く。