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
