## Matfree

### Fortran binding

行列・ベクトル積を行うルーチンを

* ベクトルサイズを渡し方
 * multiply関数の引数として渡す
 * Fortanでは、moduleの変数を使って、入力配列のサイズを指定することはできないようだ。

* 計算に必要な変数
 * moduleのプライベート変数として、定義する。

```fortran
  subroutine multiply (n, x, y) bind(c)
    implicit none
    integer(c_int), intent(in), value :: n
    double precision, intent(in) :: x(n)
    double precision, intent(out) :: y(n)
```

* ソルバには、multiply関数そのものを渡す。
 * Fortranには、moduleそのものを受け渡すことはできない。C++クラスのように、インスタンスはない。
 * Fortranには、関数ポインタは存在しない。
 * Rokkoの中で、Fortranのprocedureを関数ポインタに変換している。

offset（添字が0か1から始まるか）の問題
* 内部にoffset_変数を持たせる必要はあるか？

Fortranの文字列
* Cのように、一文字(char)か２文字(char*)以上かという区別はない。
* Rokko bindingで文字列をコピーし、最後にC_char_nullを追加して、C bindingに渡す。
