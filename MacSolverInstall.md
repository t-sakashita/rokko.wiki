## Macでの固有値ソルバのインストール

### Veclibについて
* vecLib用のリンクコマンド`-Wl,-framework -Wl,vecLib`
Mac OS X 10.10 (Yosemite) では vecLib Framework はなくなっているので、代わりに、リンクオプション`-framework Accelerate`を使う。
Mac OS X 10.9 (Mavericks)でも、`-framework Accelerate`が使える。（なので、vecLib用のリンクコマンド`-Wl,-framework -Wl,vecLib`は使わないようにする。）

### Clangコンパイラ

```
sudo port install scalapack +clang35 +openmpi
sudo port install petsc +clang35 +openmpi
sudo port install slepc +clang35 +openmpi
```