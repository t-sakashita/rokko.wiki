## Macでの固有値ソルバのインストール

## 固有値ソルバのインストールスクリプトについて
sudoが必要かどうかを自動検出

### Veclibについて
* vecLib用のリンクコマンド`-Wl,-framework -Wl,vecLib`
* Mac OS X 10.10 (Yosemite) では vecLib Framework はなくなっている。代わりに、リンクオプション`-framework Accelerate`が使える。
* Mac OS X 10.9 (Mavericks)でも、`-framework Accelerate`が使えることを確認。

→ インストール用スクリプトでは、統一的に`-framework Accelerate`を使うことにする。

### Clangコンパイラ

```
sudo port install scalapack +clang35 +openmpi
sudo port install petsc +clang35 +openmpi
sudo port install slepc +clang35 +openmpi
```
固有値ソルバのインストール
```
export PREFIX_ROKKO=$HOME/materiapps/clang35/rokko_solvers
cd rokko/3rd-party/install/ScaLAPACK
SUDO=sudo bash ./macos.sh
```

### デフォルトのMPIコンパイラの変更
```
sudo port select --set mpi openmpi-clang35-fortran
```

### MacPortsでのインストール場所
以下にインストールされる。
```
/opt/local/lib/petsc
/opt/local/lib/slepc
```
この下に、`bin/`, `include/`, `lib/`, `share/`が作られる。

## MacPortsでSLEPcをインストールした際のエラー
MacPortsでslepc-3.6.2インストールした際、configureでエラーとなった。
原因は、PETScとSLEPcに用いたclang3.6のローカルバージョンが違うことだった。
対策：
* PETScをuninstallしてcleanしてから、PETScをインストールした。
* その後、SLEPcをインストールしたら、成功。

