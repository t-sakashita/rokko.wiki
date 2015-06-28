## 固有値ソルバに渡すパラメータに共通事項

各ソルバライブラリのインターフェース（lapack/core.hppなど）での処理

1. まず、paramtersから、routineを取り出す。
2. 各ソルバのcore.hppは、routineを見て、if分岐により、呼び出す関数を判断

固有値ソルバに渡すparamtersクラス
* params
* params_out　（出力引数があるソルバの場合）


固有値を収める型
* localized_vector
* std::vector
* double*

Todo
* 直前に使ったroutineを、使い回したい事があるか？
 * ソルバライブラリごとに、直前に使ったroutine名をクラスのプライベート引数に記録しておく？


