## MPI並列プログラムのデバッグ

### sekirei@物性研でTotalViewを使用する。
```
ssh -Y sekirei
module load totalview
totalview
```

### sekirei（物性研システムB）において、スレッド並列で実行されているかのテスト
コマンド末尾に&をつけて、バックグラウンドでプログラム実行
```
mpijob -np 4 scalapack_pdsyevd_fixed_block 30000 > a.log 2>&1 &
```

以下を実行する。
```
ps aux -Lm | grep scalapack
```
```
ps -eLfm | grep scalapack
```
NLWPのコラムにスレッド数が表示される。

### ツール
* SPINDLE:　scalable dynamic library loading
* ReMPI: MPI record and reply（そろそろ公開）
 * clock delta compressionでMPI通信の順序・時刻を圧縮して管理
* STAT: stack trace analysis tool
* io-watchingdog　hangを検出する。フリーズによる計算機資源の無駄を防止

#### TAUのインストール
**準備：pdtのインストール**
* pdtはオプション要らない（-prefixでインストールを指定するだけ）
* フロントエンドでGNUコンパイラを使うため
```
./configure -prefix=
```

**TAU（paraprofを含む）のインストール**
makiでは、wgetが使えないので、PCでダウンロードして、makiに転送。
```
wget tau.uoregon.edu/ext.tgz
scp ext.tgz maki:
```
以下のように、TAUのソースディレクトリの中にext.tgzの解凍したものをおくと、ダウンロードしたのと同じ扱いができる。
```
ssh maki
cd tau-2.25
tar xvf ext.tgz
./configure -bfd=download -pdt=$HOME/pdt -pdt_c++=g++ -prefix=$HOME/tau -arch=sparc64fx -c++=mpiFCCpx -cc=mpifccpx -fortran=mpifrtpx -mpi
```

