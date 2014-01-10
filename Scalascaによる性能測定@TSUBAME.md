### CMake使用時の問題
CMakeには"skin mpicc"というコンパイラ名を渡すことはできない。CMakeによるコンパイラのチェック時にエラーとなる。  
そこで、`skin -comp=none -user -v mpicxx "$@"`という内容のbashスクリプトskin_mpicxx.shを用意し、これをCMakeのオプションCMAKE_CXX_COMPILERに渡すとチェックが通った。  
"skin mpicc"、"skin mpif90"についても同様に対応した。  

### 動的ライブラリが使用できない
Scalascaでは、動的ライブラリを使用したプログラムの性能測定はサポートしていない。  
そのため、固有値ソルバ（EigenExa等）は静的にコンパイルしておき、それを性能測定用のメインプログラムとリンクする。  
