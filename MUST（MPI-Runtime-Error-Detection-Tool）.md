# インストール

### PnMPIのインストール
cmake -D CMAKE_INSTALL_PREFIX=$HOME/install -D CMAKE_C_COMPILER=mpicc -D CMAKE_CXX_COMPILER=mpicxx -D CMAKE_BUILD_TYPE=Debug ..
CC=icc CXX=icpc FC=ifort cmake -D CMAKE_INSTALL_PREFIX=$HOME/install -D MPI_C_COMPILER=mpicc -D MPI_CXX_COMPILER=mpicxx -D MPI_Fortran_COMPILER=mpif90 -D CMAKE_BUILD_TYPE=Debug ..
make
make install

### GTIのインストール@phi
以下を追加し、extern "C"を阻止しないと、コンパイルエラー
#define _EXTERN_C_

    export GTI_HOME=$HOME/install
    CC=mpicc CXX=mpicxx FC=mpif90 cmake -D CMAKE_INSTALL_PREFIX=$HOME/install -D CMAKE_BUILD_TYPE=Release -     DPnMPI_INSTALL_PREFIX=$HOME/install ..
    make
    make install

export PATH=$PATH:$HOME/install

### MUSTのインストール

            CC=mpicc CXX=mpicxx FC=mpif90 cmake -D CMAKE_INSTALL_PREFIX=$HOME/install -D CMAKE_BUILD_TYPE=Release -DPnMPI_INSTALL_PREFIX=$HOME/install .. \
            make \
            make install

* beta version
 * MacOSX

            make F90='openmpif90 -O3 -g' F90OPT='$(F90)' CC='gcc -O3 -g' \
            CCOPT='$(CC) -funsafe-loop-optimizations -funsafe-math-optimizations -ftree-vect-loop-version -ftree-vectorize' \
            LIBS='-lscalapack -lstdc++ -framework vecLib '