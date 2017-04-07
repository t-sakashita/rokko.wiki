# PGIコンパイラのインストール

## PGIコンパイラの良い点

* OpenMPIがインストールできる。
* ScaLAPACK-2.0.2が自動でインストールされる。

## インストール

MPIを使うには、以下のパッケージが必要
```
sudo apt-get install librdmacm-dev
sudo apt-get install ibacm
```


`Vagrantfile`で、以下のように、メモリを増やす。
```
Vagrant.configure(2) do |config|

  config.vm.box = "ubuntu/xenial64"
  #config.ssh.forward_x11 = true                                                                                                                                       
  config.vm.provider "virtualbox" do |vb|
       # Display the VirtualBox GUI when booting the machine                                                                                                           
       vb.gui = true
       # Customize the amount of memory on the VM:                                                                                                                     
       vb.memory = "100524"
       config.ssh.username = "ubuntu"
  end


end
```
