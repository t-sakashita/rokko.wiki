# CMakeについて
MPIコンパイラのラッパー名にハイフンが入っていると、カレントディレクトリにラッパーがあると解釈されるようだ。  
対策：フルパスで指定する。  
例：`mpicxx-openmpi-clang34`ではなく、`/opt/local/bin/mpicxx-openmpi-clang34`を指定

