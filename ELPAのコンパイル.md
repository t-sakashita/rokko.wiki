* stable version
 * gfortran on Debian

`make F90='mpif90 -O3 -g' LIBS='-lscalapack-openmpi -lblacs-openmpi -llapack -lblas' F90OPT=$F90`

 * gfortran on MacOSX

`make F90='openmpif90 -O3 -g' LIBS='' F90OPT=$F90`