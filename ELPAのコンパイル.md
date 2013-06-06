* stable version
 * gfortran on Debian

`$ make F90='mpif90 -O3 -g' LIBS='-lscalapack-openmpi -lblacs-openmpi -llapack -lblas' F90OPT=$F90`
