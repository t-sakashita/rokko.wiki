## 固有値ソルバに渡すパラメータに共通事項

1. まず、paramtersから、routineを取り出す。
2. 各ソルバのcore.hppは、routineを見て、if分岐により、呼び出すソルバを判断

固有値ソルバに渡すparamtersクラス
* params
* params_out　（出力パラメータがあるソルバの場合）



固有値を収める型
* localized_vector
* std::vector
* double*


