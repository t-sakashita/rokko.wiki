## Rokkoコーディングルール

### Fortran
**倍精度の宣言**  
double_precisionを使う。
以下の倍精度の宣言法のうち、Fortran標準に準拠しているのは、double precisionのみ。
* real(8)
* real(c_double)
* real(kind=c_double)
* real(kind(1d0))
* double precision
参考: http://www.nag-j.co.jp/fortran/FI_4.html
* c_doubleをdouble precisionと対応している。置き換えても、コンパイル・実行時エラーは起きない。

**他の型**
* c_intはどうか？
* c_funptrは？

**コマンドライン引数の取得**

command_argument_count, get_command_argumentは、Fortran2003からの機能なので、使用して良い。  
Rokkoでは、iso_c_bindingを用いるため、Fortran2003での仕様が前提となっている。  
参考: http://www.nag-j.co.jp/fortran/tips/tips_GetCommandArgument.html
