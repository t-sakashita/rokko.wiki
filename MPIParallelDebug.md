## MPI並列プログラムのデバッグ

### sekirei@物性研でTotalViewを使用する。
```
ssh -Y sekirei
module load totalview
totalview
```

### ツール
* SPINDLE:　scalable dynamic library loading
* ReMPI: MPI record and reply（そろそろ公開）
 * clock delta compressionでMPI通信の順序・時刻を圧縮して管理
* STAT: stack trace analysis tool
* io-watchingdog　hangを検出する。フリーズによる計算機資源の無駄を防止