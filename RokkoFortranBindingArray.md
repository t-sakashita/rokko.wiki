# Fortranバインディングにおける配列のやりとり

Fortranの配列をC言語のポインタとして渡すには、配列のサイズに(:,:)を使うと、コンパイルは通るが、正しいポインタが渡されない。
そこで、配列のサイズを指定すれば、正しく渡せる。
このためのラッパーsubroutineをFortran側で書く必要がある。

```fortran
  subroutine rokko_distributed_matrix_construct_array_f(matrix, map, array) bind(c)
    use iso_c_binding
    implicit none
    type(rokko_distributed_matrix), intent(out) :: matrix
    type(rokko_mapping_bc), value, intent(in) :: map
    double precision, intent(in) :: array(:,:)
    integer :: sizes(2)

    sizes = shape(array)
    call rokko_distributed_matrix_construct_array_sizes(matrix, map, sizes(1), sizes(2), array)
  end subroutine rokko_distributed_matrix_construct_array_f
```
