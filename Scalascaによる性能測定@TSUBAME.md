### CMake使用時の問題
CMakeには"skin mpicc"というコンパイラ名を渡すことはできない。CMakeによるコンパイラのチェック時にエラーとなる。  
そこで、以下が書かれたbashスクリプトskin_mpicc.shを用意し、これをCMakeのオプションCMAKE_CXX_COMPILERに渡すとチェックが通った。
`skin -comp=none -user -v mpicc "$@"`  
"skin mpicxx"、"skin mpif90"についても同様に対応した。  