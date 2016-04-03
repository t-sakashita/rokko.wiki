## BLACSで任意のコミュニケータをとれるようにする方法


### 不要と判明した知識
`blacs_gridmap`は、`MPI_COMM_NULL`の場合、NOTINCONTEXTを設定する。
これは、他のScaLAPACK/BLACSのルーチンでは、一切チェックされない。


* BLACSでは(0,0)サイズのグリッドを使用すると、エラーとなる。

* かといって、サイズを仮に(1,1)としてみると、sys2blacs_handleでエラーとなる。これは、MPI_Group_inclに無効なプロセス番号が渡されるため。

* EigenExaでは、部分コミュニケータを使用する場合も、MPI_COMM_WORLD全体でEigenExaを呼び出す必要がある。
そのため、Rokkoでは、(0,0)サイズのグリッドの問題が起きる。


