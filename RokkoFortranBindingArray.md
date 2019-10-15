# Fortran配列をC言語に渡す方法

Fortranの配列をC言語のポインタとして渡すには、配列のサイズに`(:,:)`を使うと、コンパイルは通るが、正しいポインタが渡されない。
配列のサイズを指定すれば、正しく渡せる。

interfaceは以下の通りである。配列のサイズを`array(dim1, dim2)`と指定している。
```fortran
     subroutine rokko_distributed_matrix_construct_array_sizes(matrix, map, dim1, dim2, array) &
          bind(c)
       use iso_c_binding
       import rokko_mapping_bc, rokko_distributed_matrix
       implicit none
       type(rokko_distributed_matrix), intent(out) :: matrix
       type(rokko_mapping_bc), value, intent(in) :: map
       integer(c_int), value, intent(in) :: dim1, dim2
       double precision, intent(in) :: array(dim1, dim2)
     end subroutine rokko_distributed_matrix_construct_array_sizes
```
dim1とdim2は、C言語側にも渡されるが、C言語側では不要である。
Cバインディングからも、rokko_distributed_matrix_construct_array_sizesを使用することはない。

これを呼ぶ以下のラッパーsubroutineが必要である。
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
