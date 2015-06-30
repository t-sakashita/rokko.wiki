## MPI分散密行列のリファクタリング

solverがないと、maping_bcが作れないのは変。

mapping_bc
２つのクラスに分ける
 * mapping_global2local:     global address (2dim) ←→ local address (2dim)
 * mapping_local2array:   local address (2dim) ←→ 1 dimensional address of  array (1dim)

