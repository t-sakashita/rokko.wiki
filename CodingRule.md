## Rokkoコーディングルール

### Fortran
*倍精度の宣言*
* real(8)
* real(c_double)
* real(kind=c_double)
* real(kind(1d0))
* double precision
このうち、double precisionが正式なので、これを使う。
http://www.nag-j.co.jp/fortran/FI_4.html

c_doubleをdouble precisionに置き換えても、コンパイル・実行時エラーは起きない。

