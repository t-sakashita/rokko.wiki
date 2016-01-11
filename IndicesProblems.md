## 添字の食い違いの問題


### CRSの場合
次元：100 x 100

* C++ / C
 * 0〜99
 * end_row = 100とするべき

* end_row
 * Anasazi: 99 (1を足して100とするべき）
 * SLEPc: 100

Fortran用バインディングでは、２種類用意
* C++/C方式に準拠：0〜99
* Fortran方式：1〜100

### matrix-freeの場合
Fortranバインディングにおいて、`start_row`, `end_row`に1を足せばよいだけ。
入力ベクトル`x`と出力ベクトル`y`の添字については、Rokko側で気にする必要はない。

