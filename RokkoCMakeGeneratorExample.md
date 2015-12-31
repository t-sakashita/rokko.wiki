## ソルバがインストール済のスパコンにて、Rokkoをビルドする方法
### phi@神戸
*環境変数の設定*

CMake, Boost, Pythonのパスの設定
```
source /global/app/materiapps/tool/env.sh
```
上記で、以下が実行される。
* /home/materiapps/env.d/cmakevars.sh
* /home/materiapps/env.d/boostvars.sh
* /home/materiapps/env.d/pythonvars.sh

*固有値ソルバごとのインストール先の環境変数の設定*
```
source /home/materiapps/rokko/rokkoenv.sh
```

*build.conf*
```
[option]
CMAKE_CXX_COMPILER: mpicxx
CMAKE_C_COMPILER: mpicc
CMAKE_Fortran_COMPILER: mpif90
CMAKE_CXX_FLAGS: -std=c++11
OpenMP_CXX_FLAGS: -openmp
OpenMP_C_FLAGS:  -openmp
```

*build-rokko.conf*
```
[option]
CMAKE_BUILD_TYPE: Debug
SCALAPACK_LIB: "-lmkl_scalapack_lp64 -lmkl_blacs_intelmpi_lp64 -mkl=parallel"
BUILD_DEVELOPERS: OFF
CMAKE_INSTALL_PREFIX: $HOME/rokko_install
BUILD_Fortran_BINDING: OFF
BUILD_Python_BINDING: OFF
```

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

### MacのClang3.6
FortranではなくC++コンパイラをリンカに用いるように、以下のCMakeオプションを指定する必要がある。
`-DUSE_CXX_LINKER=ON`