## Matfree

### Fortran binding

行列・ベクトル積を行うルーチンを

* ベクトルサイズを渡し方
 * multiply関数の引数として渡す
 * moduleの変数として、渡すことはできない。
* 計算に必要な変数
 * moduleの変数として、定義する。

```fortran
  subroutine multiply (n, x, y) bind(c)
    implicit none
    integer(c_int), intent(in), value :: n
    double precision, intent(in) :: x(n)
    double precision, intent(out) :: y(n)
```

* ソルバには、multiply関数を渡す。
 * Fortranには、関数ポインタは存在しない。
 * Rokkoの中で、fortranのprocedureを関数ポインタとして渡す。
