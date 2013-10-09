# インストール

### PnMPIのインストール
cmake -D CMAKE_INSTALL_PREFIX=$HOME/install -D CMAKE_C_COMPILER=mpicc -D CMAKE_CXX_COMPILER=mpicxx -D CMAKE_BUILD_TYPE=Debug ..
make
make install

### GTIのインストール@phi
以下を追加し、extern "C"を阻止しないと、コンパイルエラー
#define _EXTERN_C_

export GTI_HOME=$HOME/install
CC=mpicc CXX=mpicxx FC=mpif90 cmake -D CMAKE_INSTALL_PREFIX=$HOME/install -D CMAKE_BUILD_TYPE=Release -DPnMPI_INSTALL_PREFIX=$HOME/install ..
make
make install