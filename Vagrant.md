# Vagrant

以下より、URLをコピー＆ペーストする。
http://www.vagrantbox.es

```
vagrant box add centos7 https://github.com/CommanderK5/packer-centos-template/releases/download/0.7.2/vagrant-centos-7.2.box
```

```
vagrant init centos7
```

```
vagrant up
```

Macでは、コマンドキーでマウスカーソルを止めるか動かすかを切り替える。

## dnfをインストール

```
yum -y install dnf
```

## GCCをインストール

```
dnf install gcc
```

## OpenMPIで必要とされるライブラリをインストール

```
dnf install librdmacm
```

extension packをダウンロードしてインストール
https://www.virtualbox.org/wiki/Downloads


## Ubuntu16 GUI
https://gist.github.com/maxivak/c318fd085231b9ab934e631401c876b1

## UbuntuをホストOSとする

```
sudo apt-get install virtualbox
sudo apt-get install vagrant
```

## VirtualBoxをCUIで使用

以下を使う。
```
vagrant ssh
```

```
http://kk6.hateblo.jp/entry/2012/02/23/013950
```
