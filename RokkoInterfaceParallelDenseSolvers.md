### 密行列ソルバ（MPI並列版）向けインターフェース

* 表中でデフォルトとは、`scalapack:`（コロンはなしでも良い）のようにライブラリ名だけが与えられた場合に選択されるルーチンを指す。

#### ScaLAPACK
##### 標準固有値問題
| Rokkoルーチン名 | 元々のルーチン名 | 解法 | 入力パラメータ（オプション） | 出力パラメータ | 備考
|:---------|:------|:---------|:--------|:-------|:-------|
| scalapack:pdsyev scalapack:qr | pdsyev | QR法 | uplow | なし | ScaLAPACKの引数なしのデフォルト
| scalapack:pdsyevx | pdsyevx | QR法/２分法 | upper_indexとlower_index（またはupper_valueとlower_value）, abstol, uplow | m, ifail | abstol>0のとき、２分法のみ, abstol<0のとき、QR法
| scalapack:bisection | pdsyevx | ２分法 | upper_indexとlower_index（またはupper_valueとlower_value）, abstol, uplow | m, fail | pdsyevxをabstol>0として使用
| scalapack:pdsyevr scalapack:mr3 | pdsyevr | MR3法 | upper_indexとlower_index（またはupper_valueとlower_value）, abstol, uplow | m, isuppz | LAPACKの固有値範囲指定ありのデフォルト
| scalapack:pdsyevd scalapack:dc | pdsyevd | 分割統治法 | uplow | なし |
