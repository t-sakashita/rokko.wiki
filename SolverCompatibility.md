## ソルバの互換性について

### 密行列
EigenExa > ELPA=Elemental=ScaLAPACK

EigenExaは、local leading dimensionに関するパディングが必要である。

### 疎行列

CRSの格納方式は統一されていないので、互換性なし

