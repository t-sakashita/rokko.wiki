## maki（富士通コンパイラ）の場合
事前準備

build.conf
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

build-rokko.conf
```
[default]
CMAKE_BUILD_TYPE: Debug
BUILD_Fortran_BINDING: OFF
```

