## 疎行列のラッパー

### SLEPc
`MatSetValues`：インデックスは全て、グローバル。
自プロセスが持っていない行を指定した場合、自動でMPI通信により、担当しているプロセスで格納されるようだ。

`INSERT_VALUES`の代わりに、`ADD_VALUES`を使うと、格納した行列の値がおかしくなる。
ADD_VALUESは、既に格納されている値にしか使えない？

### Anasazi
* `InsertGlobalValues` : rowとcolsのインデックスがローカル
* `InsertMyValues` : rowとcolsのインデックスがグローバル
