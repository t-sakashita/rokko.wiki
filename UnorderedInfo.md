# CMakeについて
MPIコンパイラのラッパー名にハイフンが入っていると、カレントディレクトリにラッパーがあると解釈されるようだ。  
ダブルクオーティションで囲んでも駄目  
対策：フルパスで指定する。  
例：`-D CMAKE_CXX_COMPILER=mpicxx-openmpi-clang34`ではなく、`-D CMAKE_CXX_COMPILER=/opt/local/bin/mpicxx-openmpi-clang34`と指定

# 動的ライブラリのパスの設定
## Macの場合
```
export DYLD_LIBRARY_PATH=$HOME/opt/clang35/Debug/lib:${DYLD_LIBRARY_PATH}
```

# CRSと２次元ブロックサイクリック行列
余りがある場合、１列目のみ

| グローバル行添字 || プロセス番号（CRS） | プロセス番号（ブロックサイクリック） | 入力行列 | 固有ベクトル | 作業領域 |
|:---------|:------|:---------|:--------|:-------|:-------|
| 0 | dsyev | 可 | 破壊 | 入力行列を上書き | 要 |
| Eigen3 | SelfAdjointEigenSolver::SelfAdjointEigenSolver(…) | 可 | 非破壊 | SelfAdjointEigenSolver::eigenvectors() |
| ScaLAPACK | pdsyev | 可 | 破壊 | 入力行列とは別の行列に格納 | 要 |

| ライブラリ | 関数・クラス名 | 固有値のみ | 入力行列 | 固有ベクトル | 作業領域 |
|:---------|:------|:---------|:--------|:-------|:-------|
| LAPACK | dsyev | 可 | 破壊 | 入力行列を上書き | 要 |
| Eigen3 | SelfAdjointEigenSolver::SelfAdjointEigenSolver(…) | 可 | 非破壊 | SelfAdjointEigenSolver::eigenvectors() |
| ScaLAPACK | pdsyev | 可 | 破壊 | 入力行列とは別の行列に格納 | 要 |
| ScaLAPACK | pdsyevd | 可 | 破壊 | 入力行列とは別の行列に格納 | 要 |
| ScaLAPACK | pdsyevx | 可 | 破壊 | 入力行列とは別の行列に格納 | 要 |
| EigenExa | eigen_sx | 不可 | 破壊 | 入力行列とは別の行列に格納 | 自動 |
| Elemental | elem::HermitianEig | 可 | 非破壊 | 入力行列とは別の行列に格納 | 自動 |
| ELPA | solve_evp_real_wrap | 不可? | ? | 入力行列とは別の行列に格納 | 自動 |