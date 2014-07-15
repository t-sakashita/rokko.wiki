サンプルの実行

以下のようなエラーが出る場合：
> 
[@ sparse]$ mpirun -np 4 ./heisenberg_crs_mpi                             
dyld: Library not loaded: libanasazitpetra.11.dylib
  Referenced from: /Users/sakashitatatsuya/build/rokko/sample/sparse/./heisenberg_crs_mpi
  Reason: image not found
dyld: Library not loaded: libanasazitpetra.11.dylib
  Referenced from: /Users/sakashitatatsuya/build/rokko/sample/sparse/./heisenberg_crs_mpi
  Reason: image not found
dyld: Library not loaded: libanasazitpetra.11.dylib
  Referenced from: /Users/sakashitatatsuya/build/rokko/sample/sparse/./heisenberg_crs_mpi
  Reason: image not found
dyld: Library not loaded: libanasazitpetra.11.dylib
  Referenced from: /Users/sakashitatatsuya/build/rokko/sample/sparse/./heisenberg_crs_mpi
  Reason: image not found

動的ライブラリとしてビルドされた固有値ソルバへのパスが通っていない可能性がある。パスを通すには、以下を$HOME/.bashrc等に書いておく：

export DYLD_LIBRARY_PATH=${DYLD_LIBRARY_PATH}:$HOME/opt/rokko/lib
