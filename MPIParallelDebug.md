## MPI並列プログラムのデバッグ

### ツール
* SPINDLE:　scalable dynamic library loading
* ReMPI: MPI record and reply（そろそろ公開）
 * clock delta compressionでMPI通信の順序・時刻を圧縮して管理
* STAT: stack trace analysis tool
* io-watchingdog　hangを検出する。フリーズによる計算機資源の無駄を防止
