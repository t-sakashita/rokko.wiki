## Rokko付属の固有値ソルバのインストールスクリプトの使い方

Rokkoのリポジトリにある：
[3rd-party/install](https://github.com/t-sakashita/rokko/tree/develop/3rd-party/install)

### 準備：ソルバのインストール先のディレクトリの作成
```
export PREFIX_ROKKO=$HOME/rokko_solvers
mkdir ${PREFIX_ROKKO}
```

### ディレクトリの構造
ソルバごとのディレクトリに、以下のスクリプトがある。
ユーザが実行するインストールスクリプト
* macos.sh　Macで、LAPACK/BLASとして、Accelerate Frameworkを使う場合のスクリプト
* intel-mkl.sh　インテルコンパイラでMKLを使う場合のスクリプト。コンパイラはmpiccなどのラッパーがある場合はそれを用いる。MPIラッパーがない場合は、iccを使い、MPI用のリンクオプションを検出する。
* fx10.sh  「京」・FX10でのインストールスクリプト
* centos.sh　Redhat系Linuxでのインストール方法。LAPACK/BLASは、yumコマンドでインストールされたものを使う。
実行する際にいるディレクトリは、どこでも良い。（カレントディレクトリが汚されることはない。）
LD_LIBRARY_PATHにパスを通す。（動的ライブラリの場合、必要）

インストールスクリプト実行後に実行するスクリプト
* link.sh　_ROOTという環境変数を作成。リンクを張る。

内部で使用されるスクリプト（ユーザは直接実行しない。）
* setup.sh   ダウンロード（できる場合）と解凍を行う。必要な場合、富士通コンパイラ向けのパッチの適用も行う。
* *.patch  自動であてられるパッチ（主に「京」/FX10用）
* version.sh　インストールするソルバのバージョン番号、パッチのバージョン番号を与える


${PREFIX_ROKKO}/rokkoenv.d
```
eigenexavars.sh@ -> rokko_solvers/eigenexa/eigenexavars.sh
petscvars.sh@ -> rokko_solvers/petsc/petscvars.sh
slepcvars.sh@ -> rokko_solvers/slepc/slepcvars.sh
```

${PREFIX_ROKKO}/rokkoenv-Debug.d/
```
eigenexavars.sh@ -> /rokko_solvers/eigenexa/Debug/eigenexavars.sh
petscvars.sh@ -> /rokko_solvers/petsc/Debug/petscvars.sh
slepcvars.sh@ -> /rokko_solvers/slepc/Debug/slepcvars.sh
```
${PREFIX_ROKKO}/rokkoenv-Release.d/
```
eigenexavars.sh@ -> /rokko_solvers/eigenexa/Release/eigenexavars.sh
petscvars.sh@ -> /rokko_solvers/petsc/Release/petscvars.sh
slepcvars.sh@ -> /rokko_solvers/slepc/Release/slepcvars.sh
```

```
固有値ソルバ名-ソルバのバージョン-パッチのバージョン
```

$PREFIX_ROKKO/eigenexa-$EIGENEXA_VERSION-$EIGENEXA_PATCH_VERSION

### EigenExa
#### ディレクトリ構造
* eigenexa:  eigenexa-2.2b-1へのリンク
* eigenexa-2.2b-1/
  * Release
  * Debug
  * eigenexavars.sh

環境変数
```
EIGENEXA_ROOTは、eigenexa-2.2b-1/を指す。
```


### 例：PETSc
#### インストール手順
機種に合わせて、以下のいずれかを実行
```
sh rokko/3rd-party/install/SLEPc/default.sh
sh rokko/3rd-party/install/PETSc/macos.sh
sh rokko/3rd-party/install/PETSc/fx10-interact.sh
sh rokko/3rd-party/install/PETSc/intel-mkl.sh
sh rokko/3rd-party/install/PETSc/centos.sh
```

#### ディレクトリ構造
```
petsc/　petsc-3.5.2-0/へのリンク
petsc-3.5.2-0/Debug
             /Release
             /petsccvars.sh
```



### 例：SLEPc
まず、PETScをインストールしておく。
SLEPcのインストールスクリプトは機種によらず共通（PETScインストール時の設定を自動で取り込むため）
```
sh rokko/3rd-party/install/SLEPc/default.sh
```
リンクを張る：
```
sh rokko/3rd-party/install/SLEPc/link.sh
```

```
slepc/　slepc-3.5.3-0/へのシンボリックリンク
slepc-3.5.3-0/Debug
             /Release
             /slepcvars.sh
```

### 例：Trilinos

## Tips
コンパイラごとにソルバのインストールディレクトリを分ける事もできる。