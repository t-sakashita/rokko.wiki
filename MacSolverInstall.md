## Macでの固有値ソルバのインストール

## 固有値ソルバのインストールスクリプトについて
sudoが必要かどうかを自動検出

### Accelerate Frameworkについて
* リンクコマンド`-framework Accelerate`
* BLAS, CBLAS, LAPACKが含まれる
  * ただし、 /usr/bin/cc 以外のコンパイラで Accelerate/Accelerate.h を読み込むとエラーになるので、CBLAS は Rokko でコンパイルしたものを利用する (2017-06-14)
  * (/System/Library/Frameworks/Accelerate.framework/Frameworks/vecLib.framework/Headers/cblas.h を直接読み込めば成功する)
  * 再現例
    ```
    $ cd rokko/3rd-party/cblas/examples
    $ echo '#include <Accelerate/Accelerate.h>' > cblas.h
    $ /usr/bin/cc cblas_example1.c -framework Accelerate # 成功
    $ /opt/local/bin/gcc cblas_example1.c -framework Accelerate # エラー
    $ rm -f cblas.h
    $ /usr/bin/cc -I/System/Library/Frameworks/Accelerate.framework/Frameworks/vecLib.framework/Headers cblas_example1.c -framework Accelerate # 成功
    $ /opt/local/bin/gcc -I/System/Library/Frameworks/Accelerate.framework/Frameworks/vecLib.framework/Headers cblas_example1.c -framework Accelerate # 成功
    ```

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
