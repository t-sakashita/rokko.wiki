## Rokko付属の固有値ソルバのインストールスクリプトの使い方

以下のディレクトリにある。
https://github.com/t-sakashita/rokko/tree/develop/3rd-party/install

### 準備：ソルバのインストール先のディレクトリの作成
```
export PREFIX_ROKKO=$HOME/rokko_solvers
mkdir ${PREFIX_ROKKO}
```

### ディレクトリの構造
* macos.sh
* intel-mkl.sh
* link.sh　_ROOTという環境変数を作成。リンクを張る。

内部で使用されるスクリプト（ユーザは直接実行しない。）
* setup.sh   ダウンロード（できる場合）と解凍を行う。
* *.patch  自動であてられるパッチ（主に「京」/FX10用）
* version.sh　インストールするソルバのバージョン番号を与える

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


### PETSc & SLEPcのインストール
#### インストール手順
sh rokko/3rd-party/install/SLEPc/default.sh

SLEPcのインストールスクリプトは機種によらず共通（PETScインストール時の設定を自動で取り込むため）
```
sh rokko/3rd-party/install/SLEPc/default.sh
```
リンクを張る：
```
sh rokko/3rd-party/install/SLEPc/link.sh
```

#### ディレクトリ構造
```
petsc/　petsc-3.5.2-0/へのリンク
petsc-3.5.2-0/Debug
             /Release
             /petsccvars.sh
```

```
slepc/　slepc-3.5.3-0/へのリンク
slepc-3.5.3-0/Debug
             /Release
             /slepcvars.sh
```