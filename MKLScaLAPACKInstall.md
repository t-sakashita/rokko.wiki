# MKLのScaLAPACKのインストール

Intelコンパイラ2015.0.090では、デフォルトでMKLのScaLAPACKがインストールされない。

以下に従って、インストール
https://software.intel.com/en-us/articles/intel-mkl-112-install-guide/

1. "Cluster support for Intel(R) 64”をインストールするコンポーネントに含めるための.cfgの書き換え
silent.cfgのバックアップをとる。
silent.cfgのCOMPONENTSを以下のように書き換える。
COMPONENTS=DEFAULTS;intel-mkl-cluster-devel__x86_64;intel-mkl-cluster-common__noarch;intel-mkl-cluster__x86_64;intel-mkl-cluster__i486;intel-mkl-cluster-devel__i486

2. 先のインストール結果をアンインストール
cd l_ccompxe_2015.0.090
./install.shを実行して、アンインストール

(3. インストール
installコマンドの実行:
./install.sh
（./install.sh --silent ./silent.cfgとオプションをつけると、アンインストールを実行した後なのに、なぜか、
```
because at least one software product component was detected as having already been installed on the system.
```
とエラーとなる。）

以上で、/home/issp/intel/mkl/lib/intel64（このシンボリックリンクが指すのは、 /home/issp/intel/composer_xe_2015.0.090/mkl/lib/intel64）にScaLAPACKのライブラリがインストールできた。
