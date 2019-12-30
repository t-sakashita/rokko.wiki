# 制限事項
## 密行列向けの任意のコミュニケータでの使用

`MPI_COMM_NULL`への対応：
- ハングアップする（ユーザ側ではじく必要がある）：Elemental, EigenExa, ScaLAPCKのpdsyevx
- 実行できる：他のScaLAPACK関数、ELPA

EigenExa
- MPI_COMM_WORLDの全プロセスで実行する必要がある。

任意のコミュニケータについて、どのソルバでも使える共通の例題プログラムは作れない。
