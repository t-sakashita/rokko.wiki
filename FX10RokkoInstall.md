### maki@物性研（FX10）の場合
*環境変数の設定*
```
source /global/app/materiapps/opt/env.sh
export ROKKO_SOLVER_ROOT=/global/app/materiapps/rokko
```
上記の環境変数だけでは、なぜか通らないので、以下も実行
```
source $ROKKO_SOLVER_ROOT/rokkoenv-Linux-s64fx-Debug.sh
```

*build.conf*
```
[option]
BLAS_LIBRARY: "-SSL2BLAMP"
BUILD_Python_BINDING: OFF
CMAKE_CXX_COMPILER: mpiFCCpx
CMAKE_CXX_FLAGS: "-Kfast -KPIC -Xg -mt"
CMAKE_C_COMPILER: mpifccpx
CMAKE_C_FLAGS: "-Kfast -KPIC -Xg -mt"
CMAKE_Fortran_COMPILER: mpifrtpx
CMAKE_Fortran_FLAGS: "-Kfast -KPIC -mt"
LAPACK_LIBRARY: -SSL2BLAMP
OpenMP_CXX_FLAGS: -Kopenmp
OpenMP_C_FLAGS: -Kopenmp
SCALAPACK_LIB: "-SCALAPACK -SSL2BLAMP"
USE_CXX_LINKER: ON
```

*build-rokko.conf*
```
[default]
CMAKE_BUILD_TYPE: Debug
BUILD_Fortran_BINDING: OFF
```

Boostのビルド済みライブラリはまだ作成されていない。
そのため、FX10用のパッチが当てられた以下のソースを読み込む。
```
BOOST_ROOT: /global/app/materiapps/tool/boost/boost_1_55_0-1
```
