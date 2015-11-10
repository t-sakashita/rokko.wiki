## Rokkoのベンチマーク方法
### 疎行列について
* block sizeによる違い
* Krylov-Schur, LOBPCG

#### SLEPc
* slepc-3.6.2のlobpcgを試すと、mfree, CRSのどちらでも、固有値が１つも収束しない。
→最小の固有値から求めて行くから。小さい固有値ほど縮退していて求めづらいのだろう。

CRSとmafreeの比較
* mfreeのdiagonal前処理の影響

LAPACKを使って、精度を確認
* コマンドラインで`-eps_type lapack`とする。
* crsは良いが、mfreeでは全く異なる値になる。

* SLEPcのLOBPCG法は、最小固有値を求めるもの。Heisenberg模型のベンチマークには使えなさそう。

1個の固有値・固有ベクトルを求めるプログラムとする。
