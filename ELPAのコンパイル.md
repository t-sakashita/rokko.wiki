# ELPAのコンパイル
# stable version
## gfortran on Debian
`
$ cd ELPA_2011.12/test
$ make F90='mpif90 -O3 -g' LIBS='-lscalapack-openmpi -lblacs-openmpi -llapack -lblas' F90OPT=$F90 
`
## 