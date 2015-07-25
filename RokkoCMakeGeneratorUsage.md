## Rokko付属のCMake生成スクリプトを用いたコンパイル方法
CMakeのコマンドライン引数は長くなるので、再利用可能なように、パラメータの一覧を整理しておきたい。

##「cmakeを実行するスクリプト」を生成
rokko/misc/cmake-generatorの中にあるpythonスクリプトであるcmake-configを用いる．
* build.conf: 使用するコンパイラコマンド等を記す．マシン、コンパイラに依存。Rokko以外でも使用する。
* build-rokko.conf: Rokkoで使用する固有値ソルバ等を指定する．
* #以降はコメントを意味する。
* CMakeのオプションは、アルファベット順に並び替えて書かれる。
* cmake-*.shが生成される。

### build.confの例
#### GNUコンパイラの場合
```
[option]
CMAKE_CXX_COMPILER: mpicxx
CMAKE_C_COMPILER: mpicc
CMAKE_Fortran_COMPILER: mpif90
CMAKE_CXX_FLAGS:
CMAKE_C_FLAGS:
CMAKE_Fortran_FLAGS:
#BOOST_INCLUDE_DIR: ~/Downloads/boost_1_53_0
OpenMP_CXX_FLAGS: -fopenmp
OpenMP_C_FLAGS:  -fopenmp
```

### build-rokko.confの例１
```
[option]
SCALAPACK_LIB: "-lmkl_scalapack_lp64 -lmkl_blacs_intelmpi_lp64 -mkl=parallel"
ELEMENTAL_DIR: /opt/nano/rokko
EIGEN_EXA_LIB: /opt/nano/rokko
ELPA_LIB: /opt/nano/rokko
TRILINOS_PREFIX: /opt/nano/rokko
CMAKE_BUILD_TYPE: Debug
CMAKE_INSTALL_PREFIX: $HOME/rokko_install
```

### build-rokko.confの例２（第２引数による場合分け）
```
[option]
SCALAPACK_LIB: "-lmkl_scalapack_lp64 -lmkl_blacs_intelmpi_lp64 -mkl=parallel"
ELEMENTAL_DIR: /opt/nano/rokko
EIGEN_EXA_LIB: /opt/nano/rokko
ELPA_LIB: /opt/nano/rokko
TRILINOS_PREFIX: /opt/nano/rokko
CMAKE_BUILD_TYPE: Debug

[default]#gcc
ROKKO_SOLVER_ROOT: $HOME/materiapps/gcc48/rokko-solvers/Debug
CMAKE_INSTALL_PREFIX: $HOME/materiapps/gcc48/rokko-install/

[clang]
ROKKO_SOLVER_ROOT: $HOME/materiapps/clang35/rokko-solvers/Debug
CMAKE_INSTALL_PREFIX: $HOME/materiapps/clang35/rokko-install/
```
cmake-config実行時の第２引数により、コンパイラ等の違いによる場合分けができる。
上記の例では、コンパイラごとにソルバの場所`ROKKO_SOLVER_ROOT`とインストールディレクトリ`CMAKE_INSTALL_PREFIX`を分けている。

### スクリプトの実行方法
あらかじめ、ビルド用ディレクトリにリポジトリのcmake-configのシンボリックリンクを作っておくと良い。
```
ln -s ~/development/rokko/misc/cmake-generator/cmake-config ~/build/cmake-config
```
rokkoのmiscディレクトリにあるpythonスクリプトcmake-configを以下のように実行する。
```
cd ~/build
./cmake-config rokko ~/development/rokko
cd rokko
make
```

## （開発者向け）全て一括で行うスクリプトを用意する
何度もビルドを繰り返す場合、以下のようなスクリプトを準備すると、便利。

./auto_rokko.sh
```
#!/bin/sh -x

rm -R $HOME/build/rokko-clang/*

cd $HOME/build
python ./cmake-config rokko $HOME/development/rokko clang

bash ./cmake-rokko-clang.sh

cd $HOME/build/rokko-clang
make -j 14
```

## 固有値ソルバの検出
CMakeに与えるオプションは、以下の通り
* ライブラリがあるディレクトルを指定
```
SCALAPACK_DIR/lib
SCALAPACK_ROOT/Debug/lib, SCALAPACK_ROOT/Release/lib
```
例：
```
SCALAPACK_DIR: $HOME/materiapps/clang35/rokko_solvers/scalapack-2.0.2-0/
```

```
SCALAPACK_LIB: $HOME/materiapps/clang35/rokko_solvers/scalapack-2.0.2-0/Debug/lib
```

* ライブラリ名までのフルパスを指定
```
SCALAPACK_LIB: $HOME/materiapps/clang35/rokko_solvers/scalapack-2.0.2-0/Debug/lib/libscalapack.dylib
```

## インストール先の情報
インストールに用いたスクリプトファイル名（intel, mac, fx10）、バージョン番号、日付が表示される。
```
[@phi install]$ export PREFIX_ROKKO=/home/materiapps/rokko
[@phi install]$ cd ~/development/rokko/3rd-party/install
[@phi install]$ bash check_version.sh
PREFIX_ROKKO=/home/materiapps/rokko
SUDO=/usr/bin/sudo
BUILD_DIR=/home/sakashita/build
SOURCE_DIR=/home/sakashita/source
ROKKO_SOLVER_ROOT: /home/materiapps/rokko
# env default 20150626 1 20150626-191423
# eigenexa intel-mkl 2.2b 2 20150626-192718
# elemental intel-mkl 0.85 1 20150626-200439
# elpa intel-mkl 201305 2 20150626-194215
# petsc intel-mkl 3.5.2 1 20150626-195515
# slepc default 3.5.3 1 20150626-195650
# trilinos intel-mkl 11.14.2 2 20150626-203004
```
