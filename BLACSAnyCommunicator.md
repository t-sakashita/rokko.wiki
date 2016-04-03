## BLACSで任意のコミュニケータをとれるようにする方法


### 不要と判明した知識
`blacs_gridmap`は、`MPI_COMM_NULL`の場合、NOTINCONTEXTを設定する。
これは、他のScaLAPACK/BLACSのルーチンでは、一切チェックされない。
