## MPI分散密行列のリファクタリング

solverがないと、maping_bcが作れないのは変。

## mapping_bcのリファクタリング

**mapping_bc**
* mapping_global2local, mapping_local2arrayを継承

**mapping_global2local**
* global address (2dim) ←→ local address (2dim)
* mapping_common_sizesを仮想継承

**mapping_local2array**
* local address (2dim) ←→ 1 dimensional address of  array (1dim)
* mapping_common_sizesを仮想継承

**mapping_common_sizes**
* m_local, n_localのみを扱うクラス

**MATRIX_MAJORの指定**
* rokko::localized_matrixではテンプレートパラメータで行っている。(Eigen3を継承しているため。)
* rokko::distributed_matrixでは、コンストラクタに渡すテンプレートパラメータで行うように変更
 * 無名引数を使って、MATRIX_MAJORを取り出している。（gridクラスと同様）
整合性がなくなるが、良いか？

### distributed_matrix
* mapping_bcをメンバ変数に持つ
* arrayの実体を持つ
Todo
* デフォルトコンストラクタは、m_global(0), n_global(0)とするべきか。
