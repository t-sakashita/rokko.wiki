### phi@神戸
*環境変数の設定*

CMake, Boost, Pythonのパスの設定
```bash
source /global/app/materiapps/tool/env.sh
```
上記で、以下が実行される。
* /home/materiapps/env.d/cmakevars.sh
* /home/materiapps/env.d/boostvars.sh
* /home/materiapps/env.d/pythonvars.sh

*固有値ソルバごとのインストール先の環境変数の設定*
```bash
source /home/materiapps/rokko/rokkoenv.sh
```


*build.conf*
```python
[option]
CMAKE_CXX_COMPILER: mpicxx
CMAKE_C_COMPILER: mpicc
CMAKE_Fortran_COMPILER: mpif90
CMAKE_CXX_FLAGS: -std=c++11
OpenMP_CXX_FLAGS: -openmp
OpenMP_C_FLAGS:  -openmp
```

*build-rokko.conf*
```python
[option]
CMAKE_BUILD_TYPE: Debug
SCALAPACK_LIB: "-lmkl_scalapack_lp64 -lmkl_blacs_intelmpi_lp64 -mkl=parallel"
BUILD_DEVELOPERS: OFF
CMAKE_INSTALL_PREFIX: $HOME/rokko_install
BUILD_Fortran_BINDING: OFF
BUILD_Python_BINDING: OFF
```

## sekirei@柏
以下のバージョンが使用可能である事を確認
* Intel compilers (version 16.0.1)
* MPI: SGI MPT version 2.12

* Rokko: version 0.4
* Boost: version 1.60.0
* Eigen ver. 3.2.7
* Dense eigensolvers: EigenExa 2.3d, ELPA 2015.11.001, Elemental 0.85, ScaLAPACK (Intel MKL)
* Sparse eigensolvers: Trilinos 12.4.2, SLEPc 3.6.2

**build.conf**
```
[option]
CMAKE_CXX_COMPILER: mpicxx
CMAKE_C_COMPILER: mpicc
CMAKE_Fortran_COMPILER: mpif90
```

**build-rokko.conf**
```python
[default]
BUILD_Python_BINDING: OFF
CMAKE_INSTALL_PREFIX: $WORK/materiapps-intelmpi/rokko
SCALAPACK_LIB: "-lmkl_scalapack_lp64 -lmkl_blacs_intelmpi_lp64 -mkl=parallel"
ELPA_INCLUDE_DIR: $WORK/materiapps-intelmpi/elpa-2015.11.001-1/Release/include/elpa_openmp-2015.11.001/modules
ROKKO_SOLVER_ROOT: $WORK/materiapps-intelmpi
BOOST_ROOT: $WORK/materiapps-intelmpi/boost/boost-1.60.0-1

[sgimpt]
CMAKE_CXX_FLAGS: -mt
CMAKE_C_FLAGS: -mt
CMAKE_Fortran_FLAGS: -mt
MPI_CXX_LIBRARIES: -mt
MPI_C_LIBRARIES: -mt
MPI_Fortran_LIBRARIES: -mt
MPI_CXX_INCLUDE_PATH: /home/app/mpt/mpt-2.12-p11218/include
MPI_C_INCLUDE_PATH: /home/app/mpt/mpt-2.12-p11218/include
MPI_Fortran_INCLUDE_PATH: /home/app/mpt/mpt-2.12-p11218/include
ROKKO_SOLVER_ROOT: $WORK/materiapps-mt
SCALAPACK_LIB: "-lmkl_scalapack_lp64 -lmkl_blacs_sgimpt_lp64 -mkl=parallel"
```

SGIMPTを使った場合、生成されたコマンド：
```bash
cmake /home/k0221/k022100/development/rokko -DBUILD_Python_BINDING=OFF -DCMAKE_CXX_COMPILER=mpicxx -DCMAKE_CXX_FLAGS=-mt -DCMAKE_C_COMPILER=mpicc -DCMAKE_C_FLAGS=-mt -DCMAKE_Fortran_COMPILER=mpif90 -DCMAKE_Fortran_FLAGS=-mt -DCMAKE_INSTALL_PREFIX=/work/k0221/k022100/build -DELPA_INCLUDE_DIR=/work/k0221/k022100/materiapps-mt/elpa-2015.11.001-1/Release/include/elpa_openmp-2015.11.001/modules -DMPI_CXX_INCLUDE_PATH=/home/app/mpt/mpt-2.12-p11218/include -DMPI_CXX_LIBRARIES=-mt -DMPI_C_INCLUDE_PATH=/home/app/mpt/mpt-2.12-p11218/include -DMPI_C_LIBRARIES=-mt -DMPI_Fortran_INCLUDE_PATH=/home/app/mpt/mpt-2.12-p11218/include -DMPI_Fortran_LIBRARIES=-mt -DROKKO_SOLVER_ROOT=/work/k0221/k022100/materiapps-mt
```

## enaga@柏

**build.conf**
```python
[option]
CMAKE_CXX_COMPILER: mpicxx
CMAKE_C_COMPILER: mpicc
CMAKE_Fortran_COMPILER: mpif90
```

**build-rokko.conf**
```python
[option]
CMAKE_BUILD_TYPE: Debug
CMAKE_INSTALL_PREFIX: $PREFIX_ROKKO/rokko_install
SCALAPACK_LIB: "-lmkl_scalapack_lp64 -lmkl_blacs_sgimpt_lp64 -mkl=parallel"
BOOST_ROOT: $WORK/build/boost_1_72_0
BUILD_Fortran_BINDING: ON
BUILD_Python_BINDING: OFF
BUILD_BENCHMARKS: ON
```
ここで、`BOOST_ROOT`は、Boostソースファイルを解凍したディレクトリを指している。

~/.bashrcに以下を追記する。
```bash
alias cmake-config=$HOME/development/rokko/misc/cmake-generator/cmake-config
```

```bash
cmake-config rokko ~/development/rokko
```

生成されたコマンド：
```bash
cmake /home/k0010/k001007/development/rokko -DBOOST_ROOT=$WORK/build/boost_1_72_0 -DBUILD_BENCHMARKS=ON -DBUILD_Fortran_BINDING=ON -DBUILD_Python_BINDING=OFF -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=mpicxx -DCMAKE_C_COMPILER=mpicc -DCMAKE_Fortran_COMPILER=mpif90 -DCMAKE_INSTALL_PREFIX=$PREFIX_ROKKO/rokko_install -DSCALAPACK_LIB="-lmkl_scalapack_lp64 -lmkl_blacs_sgimpt_lp64 -mkl=parallel"
```

