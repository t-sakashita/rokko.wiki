# 疎行列での、任意のMPIコミュニケータ対応

## MPIコミュニケータに保持するべきクラス

* parallel_sparse_evで持つべき。
* distributed_crs_matrixではない。

異なるMPIコミュニケータを複数を使いたい場合は、parallel_sparse_evを複数宣言するべき。

MPIコミュニケータの渡し方
https://github.com/trilinos/Trilinos_tutorial/wiki/EpetraLesson01

* distributed_vectorは、ライブラリにもコミュニケータにも依存していない。

共通化したrokko::mapping_1dを復活させ、そのメンバ関数
* num_local_rows

