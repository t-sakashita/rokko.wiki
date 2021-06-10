## Python関連のインストール

### Macの場合
Rokko本体とmpi4pyのインストールで使用するMPIは同じでなければならない。

Macにおいて、OpenMPIを使ったインストール方法
```bash
sudo port install py27-mpi4py +openmpi
```

Macにおいて、pipを用いたインストール方法
```bash
sudo pip-3.9 install mpi4py
```

Ubuntuの場合

```bash
sudo pip numpy
```

*注* 以下で使用するMPIは同じである必要がある。
* Pythonのビルド
* ソルバのビルド
* Rokkoのビルド

Intel MPIを使う場合は、Pythonやmpi4pyのビルドもIntel MPIで行わなければならないはず。
