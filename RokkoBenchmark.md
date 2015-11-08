## Rokkoのベンチマーク方法
### 疎行列について
* block sizeによる違い
* Krylov-Shucr, LOBPCG

#### SLEPc
* slepc-3.6.2のlobpcgを試すと、mfree, CRSのどちらでも、固有値が１つも収束しない。ソルバのバグ？

CRSとmafreeの比較
* mfreeのdiagonal前処理の影響

