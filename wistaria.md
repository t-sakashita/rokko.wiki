| ライブラリ | 関数・クラス名 | 固有値のみ | 入力行列 | 固有ベクトル |
|:---------|:------|:---------|:--------|:-------|
| LAPACK | dsyev | 可 | 破壊 | 入力行列を上書き |
| Eigen3 | SelfAdjointEigenSolver::SelfAdjointEigenSolver(…) | 可 | 非破壊 | SelfAdjointEigenSolver::eigenvectors() |
| EigenExa | eigen_sx | 不可 | 破壊 | 入力行列とは別の行列に格納 |