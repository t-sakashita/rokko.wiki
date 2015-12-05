## Rokkoのデバッグルーチン

### 疎行列向け
matrix market方式でファイルに書き出し、`diff`をとる。

```
cd example/cxx/sparse
```

* CRS
```
mpirun -np 8 ./heisenberg_ladder_crs_matrix_market slepc 6 > heisenberg6_crs_slepc_np1.out
mpirun -np 8 ./heisenberg_ladder_crs_matrix_market slepc 6 > heisenberg6_crs_slepc_np8.out
mpirun -np 8 ./heisenberg_ladder_crs_matrix_market anasazi 6 > heisenberg6_crs_anasazi_np1.out
mpirun -np 8 ./heisenberg_ladder_crs_matrix_market anasazi 6 > heisenberg6_crs_anasazi_np8.out
```

* mfree
```
mpirun -np 8 ./heisenberg_ladder_mfree_matrix_market slepc 6 > heisenberg6_mfree_np1.out
mpirun -np 8 ./heisenberg_ladder_mfree_matrix_market slepc 6 > heisenberg6_mfree_np8.out
```
