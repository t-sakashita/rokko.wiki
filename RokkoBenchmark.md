## Rokkoのベンチマーク方法
### 疎行列について
* block sizeによる違い
* Krylov-Shucr, LOBPCG

#### SLEPc
* slepc-3.6.2のlobpcgを試すと、mfree, CRSのどちらでも、固有値が１つも収束しない。ソルバのバグ？
  slepc-3.6.2は、MacPortsではエラーとなる。phi@神戸でインストールして試した。
```
sudo port install slepc +clang35+openmpi
```
clang35では成功

CRSとmafreeの比較
* mfreeのdiagonal前処理の影響

LAPACKを使って比較
* コマンドラインで`-eps_type lapack`とする。
* crsは良いが、mfreeでは全く異なる値になる。

1個の固有値・固有ベクトルを求めるプログラムとする。
