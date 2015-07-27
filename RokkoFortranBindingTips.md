## offset（添字が0か1から始まるか）の問題
* 内部にoffset_変数を持たせる必要はあるか？

## Fortranの文字列
* Cのように、一文字(char)か２文字(char*)以上かという区別はない。
* Rokko bindingで文字列をコピーし、最後にC_char_nullを追加して、C bindingに渡す。
* Fortran2003からサポートされているdynamic allocatedを使って、文字列を宣言する。
 * これを使うと、trimをしなくても済む。
 * 文字列変数の使い回しも容易？
```fortran
  character(len=:), allocatable :: str
```
