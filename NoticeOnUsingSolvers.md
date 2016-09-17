## ソルバ使用上の注意

### Anasazi

Riemann Trust Region法の制限事項：
* 固有値を求める順序は、"SR"か"LR"
* Block sizeは、求める固有値数よりも大きくとる必要がある。
以上を守らないと、実行時エラーとなる。
