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
余りがある場合、CRSと２次元ブロックサイクリック行列で余った行の割り当て方が異なる。
0プロセス(0~2)、4x4サイズの行列

１列目のみ表示：

| グローバル行添字 | プロセス番号（CRS） | プロセス番号（ブロックサイクリック） |
|:---------|:------|:---------|:---------|
| 0 | 0 | 0 |
| 1 | 0 | 1 |
| 2 | 1 | 2 |
| 3 | 2 | 0 |
