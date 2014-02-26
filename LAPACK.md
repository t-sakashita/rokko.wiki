# Netlib LAPACK

線形計算ライブラリ

## 実装されている固有値問題の解法

* [Householder](Householder)+[QR](QR)
* [Householder](Householder)+[分割統治法+QR](DC)
* [Householder](Householder)+[二分法](Bisection)
* [Householder](Householder)+[MR3](MR3)

## 並列化

なし

## このライブラリを使用しているライブラリ、パッケージ

* 固有値ソルバライブラリ: [EigenExa](EigenExa), [ELPA](ELPA)
* 線形計算ライブラリ: [ARPACK](ARPACK), [BLOPEX](BLOPEX), [Elemental](Elemental), [ScaLAPACK](ScaLAPACK), [SLEPc](SLEPc)
* 厳密対角化パッケージ: [ALPS](ALPS), [SPINPACK](SPINPACK)

## 関連するウェブページ

* http://www.netlib.org/lapack/

* [一覧に戻る](EigenvalueAlgorithms)
