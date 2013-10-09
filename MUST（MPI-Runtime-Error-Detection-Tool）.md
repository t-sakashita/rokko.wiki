# インストール


cmake -D CMAKE_INSTALL_PREFIX=$HOME/install/pnmpi -D CMAKE_C_COMPILER=mpicc -D CMAKE_CXX_COMPILER=mpicxx -D CMAKE_BUILD_TYPE=Debug ..
make
make install
