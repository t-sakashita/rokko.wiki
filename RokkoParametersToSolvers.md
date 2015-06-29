## 固有値ソルバに渡すパラメータに共通事項

各ソルバライブラリのインターフェース（lapack/core.hppなど）での処理

1. まず、paramtersから、routineを取り出す。
2. 各ソルバのcore.hppは、routineを見て、if分岐により、呼び出す関数を判断


charや文字列で登録したパラメータの取得
 * LAPACKのrange='A'が該当
 * `get_string`関数を用いて、std::string型で取り出す。
 * すると、char型か文字列かによるヌル文字の有無を分けて処理する必要がなくなる。
 * 取得の際には、`get_string`を使う際には、テンプレートパラメータにより元の型を指定しなくて良い、という利点がある。

```C++
  params.set("upper_limit", 1.2);
  params.set("lower_limit", 0.1);
  //params.set("upper_limit", 5);
  //params.set("lower_limit", 3);
```

## 備考：`upper_value`と`upper_index`（lower_value`と`lower_index`）を共通にしなかった理由
当初、`upper_limit`と`lower_limit`で、以下の型によって自動的に意味を変えようとしていた。
* int型：求める固有値の番号
* double型：求める固有値の値の範囲
* メリット：そうすると、エラーチェックが楽になる。
* デメリット：整数ではなく倍精度を意味したいのに、うっかりピリオドを忘れてしまうと、意味が変わってしまうため。Kかもしれない。
```C++
  params.set("upper_limit", 5.);  // upper_indexを意味
  params.set("upper_limit", 5);  // upper_valueを意味
```

固有値ソルバに渡すparamtersクラス
* params （入力引数）
 * ソルバへのオプションパラメータがない場合、省略可能。その場合、空のparrametersクラスがソルバラッパーに渡される。
* params_out　（出力引数があるソルバの場合）
 * 与えられない場合は、出力引数は捨てられる。

固有値を収める型
* localized_vector
* std::vector
* double*

### ソルバラッパーの共通形式
各ソルバのラッパーでは、以下の基本形のみを用意する。
**基本形**
* 固有値のみ
```C++
int diagonalize(localized_matrix<double, MATRIX_MAJOR>& mat, double* eigvals,
            rokko::parameters const& params, timer& timer)
```
* 固有値・固有ベクトル
```C++
int diagonalize_r(localized_matrix<double, MATRIX_MAJOR>& mat, double* eigvals,
		  localized_matrix<double, MATRIX_MAJOR>& eigvecs,
		  rokko::parameters const& params, timer& timer)
```
diagonalize関数をオーバーロードする。
最終的には、上記の「基本形」を呼び出すようにする。
インターフェースのクラス（serial_dense_solverなど）で、オーバーロードする。
* diagonalize関数のオーバーロードを使って、できるだけ引数の数を減らす。

* ルーチン名が、routine引数とparametersの中の両方が与えられた場合は、routine引数の方が使われる。

Todo
* 直前に使ったroutineを、使い回したい事があるか？
 * ソルバライブラリごとに、直前に使ったroutine名をクラスのプライベート引数に記録しておく？

