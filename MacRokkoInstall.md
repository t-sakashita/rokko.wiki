### MacのClang3.6
FortranではなくC++コンパイラをリンカに用いるように、以下のCMakeオプションを指定する必要がある。
`-DUSE_CXX_LINKER=ON`

```bash
cmake ~/development/rokko -DCMAKE_CXX_COMPILER=mpicxx -DCMAKE_C_COMPILER=mpicc -DCMAKE_Fortran_COMPILER=mpif90 -DCMAKE_BUILD_TYPE=Debug -DBUILD_BENCHMARKS=ON -DCMAKE_INSTALL_PREFIX=~/rokko/rokko -DBUILD_Python_BINDING=ON -DPYBIND11_PYTHON_VERSION=3.6 -DLAPACK_LIBRARIES="-Wl,-framework -Wl,Accelerate" -DBLAS_LIBRARIES="-Wl,-framework -Wl,Accelerate"
```
