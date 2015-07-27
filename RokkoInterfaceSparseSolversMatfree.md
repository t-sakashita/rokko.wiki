## Matfree

### Fortran binding

行列・ベクトル積を行うルーチンを

* ベクトルサイズの渡し方
 * multiply関数の引数として渡す
 * Fortanでは、moduleの変数を使って、入力配列のサイズを指定することはできないようだ。
```fortran
  subroutine multiply (n, x, y) bind(c)
    implicit none
    integer(c_int), intent(in), value :: n
    double precision, intent(in) :: x(n)
    double precision, intent(out) :: y(n)
```

* 計算に必要な変数
 * moduleのプライベート変数として、定義する。

* ソルバには、multiply関数そのものを渡す。
 * Fortranには、moduleそのものを受け渡すことはできない。moduleは一つだけで、C++クラスのように、複数のインスタンスは作れない。
 * Fortranには、関数ポインタは存在しない。
 * Rokkoの中で、Fortranのprocedureを関数ポインタに変換している。

offset（添字が0か1から始まるか）の問題
* 内部にoffset_変数を持たせる必要はあるか？

Fortranの文字列
* Cのように、一文字(char)か２文字(char*)以上かという区別はない。
* Rokko bindingで文字列をコピーし、最後にC_char_nullを追加して、C bindingに渡す。
* Fortran2003からサポートされているdynamic allocatedを使って、文字列を宣言する。
 * これを使うと、trimをしなくても済む。
 * 文字列変数の使い回しも用意。
```fortran
  character(len=:), allocatable :: str
```