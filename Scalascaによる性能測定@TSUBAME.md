## CMake使用時の問題
CMakeには"skin mpicc"というコンパイラ名を渡すことはできない。
そこで、以下が書かれたbashスクリプトskin_mpicc.shを用意し、これをCMakeのオプション
    skin -comp=none -user -v mpicc "$@"
mpicxxについても同様に対応した。

`aa`
