Manual (in Japanese)

CMakeを実行するまで
自分の環境に合わせてbuild.confを書き換える．
[option]
CMAKE_CXX_COMPILER: mpiicpc
CMAKE_C_COMPILER: mpiicc
CMAKE_Fortran_COMPILER: mpiifort
CMAKE_CXX_FLAGS:-trace
CMAKE_C_FLAGS:-trace
CMAKE_Fortran_FLAGS:-trace
Boost_ROOT_DIR: /opt/local/boost_1_54_0
OpenMP_CXX_FLAGS: -openmp
OpenMP_C_FLAGS:  -openmp
