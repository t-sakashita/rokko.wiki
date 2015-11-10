## Rokkoのベンチマーク方法
### 疎行列について
* block sizeによる違い
* SLEPcはKrylov-Schur, Anasaziでベンチマークするのが妥当か。
* SLEPcはLOBPCG, AnasaziはKrylov-Schurとすると収束しない。
* 1個の固有値・固有ベクトルを求めるプログラムとする。（Anasaziのソルバがブロック版であることは生かせないが。）

#### SLEPc
* slepc-3.6.2のlobpcgを試すと、mfree, CRSのどちらでも、固有値が１つも収束しない。
→最小の固有値から求めて行くから。Heisenbergの場合、小さい固有値ほど縮退していて求めづらいのだろう。
* 大きい順にスケールを変えようとすると、サポートされていないとエラー。
```
mpirun -np 1 ./ex1 -eps_type lobpcg -eps_lobpcg_blocksize 6 -eps_largest_real
```
* ユーザの方で行列の大小反転させてソルバに与えても良いが、そうすると、ソルバそのものの比較ではなくなってしまう。

LAPACKを使って、精度を確認
* コマンドラインで`-eps_type lapack`とする。
* crsは良いが、mfreeでは全く異なる値になる。mfreeでSLEPCからlapackは呼び出せない？

* SLEPcのLOBPCG法は、最小固有値を求めるもの。Heisenberg模型のベンチマークには使えなさそう。



SLEPcの場合：CRSとmafreeの比較の注意
* mfreeのdiagonal前処理の影響