## BLACSで任意のコミュニケータをとれるようにする方法

文書： www.netlib.org/blacs/mpiblacs_issues.ps

* BLACSでは(0,0)サイズのグリッドを使用すると、エラーとなる。

* かといって、サイズを仮に(1,1)としてみると、`sys2blacs_handle`でエラーとなる。これは、MPI_Group_inclに無効なプロセス番号が渡されるため。

* EigenExaでは、部分コミュニケータを使用する場合も、MPI_COMM_WORLD全体でEigenExaを呼び出す必要がある。

* MPI_COMM_NULLには、その意味から、(0,0)サイズのグリッドを割り当てるのが合理的である。
そのため、Rokkoでは、(0,0)サイズのグリッドの問題が起きる。

* Rokkoのgridやmapping_bcでも、各種のサイズ計算の際にゼロ割の例外が起こる：
```
mapping_bc<matrix_col_major> default_mapping(int dim, grid const& g)  const {
    // Determine mb, nb, lld, larray
    int mb, nb;
    if (g.get_nprow() != 0)  mb = dim / g.get_nprow();
    else  mb = 1;
    if (g.get_npcol() != 0)  nb = dim / g.get_npcol();
    else  mb = 1;
    if (mb == 0)  mb = 1;
    if (nb == 0)  nb = 1;
    // Note: it should be that mb = nb in pdsyev.
    int b = std::min(mb, nb);
    return mapping_bc<matrix_col_major>(dim, b, g);
  }
```


### 不要と判明した知識
`blacs_gridmap`は、`MPI_COMM_NULL`の場合、`NOTINCONTEXT`という定整数を設定する。
これは、他のScaLAPACK/BLACSのルーチンでは、一切チェックされないので無意味。
ScaLAAPCKの各ルーチンにおいて、プロセスが`NOTINCONTEXT`である場合、はじいている訳ではない。

netlibのBLACSは、全てC言語で書かれている。
Fortan版コミュニケータは、`MPI_Fint`ではなく、じかに`int`型で扱われている。MPI実装によってはエラーとならないか？
