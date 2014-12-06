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

