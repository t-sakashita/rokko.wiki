* stable version
* gfortran on Debian

`make F90='mpif90 -O3 -g' LIBS='-lscalapack-openmpi -lblacs-openmpi -llapack -lblas' F90OPT=$F90`

* gfortran on MacOSX

`make F90='openmpif90 -O3 -g' LIBS='' F90OPT=$F90`

* beta version

* development version
* MacOSX

`make CC="gcc-mp-4.7 -O3" CCOPT="gcc-mp-4.7 -O3" F90="openmpif90 -O3 -ffree-line-length-none" F90OPT="openmpif90 -O3 -ffree-line-length-none" LIBS="-L$HOME/opt/rokko/lib -lscalapack -framework vecLib"`
