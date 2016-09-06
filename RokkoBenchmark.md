## Rokkoのベンチマーク方法

[バッチスクリプトの例](wiki/ExampleBatchScripts)

### 全体的な方針

ソルバを直接使用した場合と、Rokkoを通して使用した場合の計算時間を比較して、Rokkoラッパーの薄さを評価したい。
できれば、対角部分に絞って比較したいが、それはできない。
なぜなら、Rokkoのdiagonalize関数には、対角化関数の呼び出し以外にも、ソルバごとの固有の処理（ライブラリの初期化、ソルバ固有値の行列型を生成する箇所）が押し込められているため。

そこで、ソルバ初期化、行列生成、対角化、ソルバ終了までのそれぞれの実行時間を比較する。
以下のプログラムを用意する。
* ソルバが書かれた言語での使用プログラム（ScaLAPACKおよびEigenExaの場合、Fortran）
* Rokkoインターフェースを使用したプログラム

以下の点に注意：
* できるだけ余分な部分を削ぎ落とし、同じ機能を持たせる。
* 測定区間に表示部分は入れない。

### 密行列
#### ScaLAPACK
* ライブラリが書かれた言語であるFortran77で書く。
* Fortran77なので、行列の次元を動的に決めることはできない。

### 疎行列について
* SLEPcはKrylov-Schur, Anasaziでベンチマークするのが妥当か。
* SLEPcはLOBPCG, AnasaziはKrylov-Schurとすると収束しない。
* 1個の固有値・固有ベクトルを求めるプログラムとする。（Anasaziのソルバがブロック版であることは生かせないが。）
* block sizeが大きいと収束しないから、その考察は別の機会に。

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

SLEPc付属のサンプルプログラムでは、LOBPCGとLAPACKの結果が一致することを確認。
```
cd rokko/developer/norokko_slepc
mpirun -np 1 ./ex1 -eps_type lobpcg -eps_lobpcg_blocksize 5
```

```
mpirun -np 1 ./ex1 -eps_type lapack
```


CRSとmfreeの比較の際の注意
* mfreeのdiagonal前処理の影響


## ビルドの際の注意
RokkoなしのELPAのベンチマークを行う際には、ELPAのビルド時に作られた.modファイルの場所を指定して、Rokkoをビルドする必要がある。
```
ELPA_INCLUDE_DIR: /home/rokko/elpa/Debug/include/elpa_openmp-2016.05.003/modules
```

## 計測の方法
* プロセス間にばらつきがある場合は、`MPI_Wtime`の前に`MPI_Barrier()`を置く。
* この場合、`MPI_Barrier()`の実行時間も計測時間に含まれてしまう。
https://www.j-focus.or.jp/old_site/activities/20090616pic/mpi-bench.pdf