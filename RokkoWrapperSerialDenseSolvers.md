## 逐次密行列ソルバ向けラッパーの実装

### Eigen3の固有値ソルバ
* lower partのみが使われる。
* upper partを読むようには、できない。

[Eigen3のmajorやlocal dimensionについて](RokkoDeveloperEigen3)

### LAPACK

* 現在、Rokkoでは、LAPACKのドライバルーチンを呼ぶようになっている。
* Todo: 直接、三重対角化や三重対角行列向け固有値ルーチン(`dstebz`など)を呼び出さないと使えない機能があるかも。

LAPACKルーチンのマニュアル（ソースコード中のコメント）
http://www.netlib.org/lapack/explore-html/d2/d97/dsyevx_8f.html

### 共通事項
以下を、固有値分解を行う行列、固有ベクトルを収める行列について別の値を設定することができる。
* 固有ベクトル一本のサイズ
 * column-majorでは、行数。row-majorでは、列数。
 * LAPACKの場合、入力パラメータ'N'
 * Eigen3の場合
  * column-majorではrows()。row-majorではcols()。
  * innterSize()で求められる。
* 固有ベクトルの数
 * column-majorでは、列数。row-majorでは、行数。
 * LAPACKの場合、出力パラメータm
 * Eigen3の場合
  * column-majorではcols()。row-majorではrows()。
  * outerSize()で求められる。

### Todo
* verboseオプション
 * verboseレベルを用意
* 表示する事項
 * 選択したソルバで使われなかったパラメータ
* ソルバのヘルプ関数を用意
 * 必須パラメータ、オプションパラメータを出力



