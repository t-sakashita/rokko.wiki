# internal wrappersの階層

LAPACKは、all possible argumentsを含んでいる。

* C++
  * 第１段階：ポインタ*から参照&にラップする。float / double、complexの有無のオーバーロードによる名前の統一。
  * 第２段階：引数をテンプレート化できる。static_assert。不要なパラメータの省略。
* C
  * subroutineのinfoを戻り値とする。
* Fortran77

## 検討事項

Fortran77のFortran95/2003化は必要か？
