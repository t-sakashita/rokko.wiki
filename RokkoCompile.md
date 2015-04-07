# Rokkoのコンパイル

## CMake オプション

### 固有値ライブラリの指定

固有値ライブラリ(Scalapack, EigenExa, Elemental, Elpa, PETSc, SLEPc, Anasazi)は以下の順序で検索される

* CMake変数 (固有値ライブラリ名)_DIR (SCALAPACK_DIR, EIGENEXA_DIR, ELEMENTAL_DIR, ELPA_DIR, PETSC_DIR, SLEPSC_DIR, ANASAZI_DIR)が設定されている場合にはそのディレクトリ
* 上記の変数が指定されていない場合、以下の順序で検索

    1. CMake変数 ROKKO_SOLVER_DIR
    2. 環境変数 ROKKO_SOLVER_DIR
    3. CMake変数 CMAKE_INSTALL_PREFIX
    4. $HOME/opt/rokko/
    5. $HOME/opt/
    6. /opt/rokko/
    7. /opt/

##「cmakeを実行するスクリプト」を生成
rokko/misc/cmake-generatorの中にあるpythonスクリプトであるcmake-configを用いる．
* build.conf: 使用するコンパイラコマンド等を記す．マシン、コンパイラに依存。Rokko以外でも使用する。
* build-rokko.conf: Rokkoで使用する固有値ソルバ等を指定する．
* #以降はコメントを意味する。

### build.confの例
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

### build-rokko.confの例２（コンパイラ等の違いによる場合分けもできる。）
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
CMakeに与える引数
### ライブラリがあるディレクトルを指定
```
SCALAPACK_DIR/lib
SCALAPACK_ROOT/Debug/lib, SCALAPACK_ROOT/Release/lib
### ライブラリ名までのフルパスを指定
```
SCALAPACK_LIB: $HOME/materiapps/clang35/rokko_solvers/scalapack-2.0.2-0/Debug/lib/libscalapack.dylib
```