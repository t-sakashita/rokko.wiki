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

**mapping_bcのコンストラクタでの処理**
* optimized_mappingを返すコンストラクタは、メンバ変数の初期値の代入で処理ができない。
* そのため、スーパークラスmapping_global2local, mapping_local2arrayのメンバ変数の初期化には、それらのデフォルトコンストラクタが呼び出される。
* スーパークラスmapping_global2local, mapping_local2arrayの何もしないデフォルトコンストラクタは必要。

### distributed_matrix
* mapping_bcをメンバ変数に持つ
* arrayの実体を持つ

distributed_matrixのメンバ関数
* するもの
  * get_m_local(),translate_l2g()などユーザが使う関数は、distributed_matrixにも実装
  * mat.get_mapping().get_m_local()だけでなく、mat.get_m_local()と書ける。
* しないもの
  * set_lld()などdistributed_matrixの初期化時にしか利用せず、ユーザが直接使用することは少ない。
  * このようなメンバ関数に関しては、get_mapping()を通して呼び出すようにする。

Todo
* デフォルトコンストラクタは、m_global(0), n_global(0)とするべきか。