## 逐次密行列ソルバ向けラッパーの実装

### Eigen3の固有値ソルバ
* lower partのみが使われる。
* upper partを読むようには、できない。

[Eigen3の行列について](RokkoDeveloperEigen3)

### LAPACK

* 現在、Rokkoでは、LAPACKのドライバルーチンを呼ぶようになっている。
* 直接、三重対角化や三重対角行列向け固有値ルーチン(`dstebz`など)を呼び出さないと使えない機能があるかも。

LAPACKルーチンのマニュアル（ソースコード中のコメント）
http://www.netlib.org/lapack/explore-html/d2/d97/dsyevx_8f.html

### 共通事項
固有値分解を行う行列、固有ベクトルを収める行列において、以下を異なる値が設定できるようになっている。
* 固有ベクトル一本のサイズ
 * column-majorでは、列数。row-majorでは、行数を意味する。
 * LAPACKの入力パラメータ'N'
 * Eigen3では、innterSize()
* 固有ベクトルの数
 * column-majorでは、列数。row-majorでは、行数を意味する。
 * LAPACKの入力パラメータ'N'
 * rows()
 * Eigen3では、outerSize()を使うべき

### Todo
* verboseオプション
 * verboseレベルを用意
* 表示する事項
 * 選択したソルバで使われなかったパラメータ
* ソルバのヘルプ関数を用意
 * 必須パラメータ、オプションパラメータを出力



