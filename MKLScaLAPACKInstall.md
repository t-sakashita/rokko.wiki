# MKLのScaLAPACKのインストール

Intelコンパイラ2015.0.090では、デフォルトでMKLのScaLAPACKがインストールされない。

以下に従って、インストール
https://software.intel.com/en-us/articles/intel-mkl-112-install-guide/

1. "Cluster support for Intel(R) 64”をインストールするコンポーネントに含めるための.cfgの書き換え
* silent.cfgを念のためバックアップ
* silent.cfgのCOMPONENTSを以下のように書き換え
```
COMPONENTS=DEFAULTS;intel-mkl-cluster-devel__x86_64;intel-mkl-cluster-common__noarch;intel-mkl-cluster__x86_64;intel-mkl-cluster__i486;intel-mkl-cluster-devel__i486
```

3. インストール
installコマンドの実行:
```
./install.sh
```

4. アンインストール（以前のインストールが残っている場合 or 失敗して、やり直す場合）
インストールに先だって、アンインストールしておく。
```
cd l_ccompxe_2015.0.090
./install.sh
```
メニューでアンインストールを選択

備考：
```
./install.sh --silent ./silent.cfg
```
とオプションをつけると、アンインストールを実行した後なのに、なぜか、
```
because at least one software product component was detected as having already been installed on the system.
```
とエラーとなる。

以上で、ScaLAPACKのライブラリがインストールできた。
phi@神戸の場合```/home/issp/intel/mkl/lib/intel64```（このシンボリックリンクが指すのは、 /home/issp/intel/composer_xe_2015.0.090/mkl/lib/intel64）