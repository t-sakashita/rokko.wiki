## 固有値ソルバに渡すパラメータ

### 密行列ソルバについて

#### LAPACK
| ライブラリ名 | Rokkoルーチン名 | 元々のルーチン名 | 解法 | 入力パラメータ（オプション） | 出力パラメータ |
|:---------|:------|:---------|:--------|:-------|:-------|
| LAPACK | dsyev | dsyev | QR法 | matrix_type(uplow) | |
| LAPACK | dsyevx | dsyevx | ２分法 | upper_limit, lower_limit, abstol, matrix_type(uplow) | m, ifail |
| LAPACK | dsyevr | dsyevr | MR3法 | upper_limit, lower_limit, abstol, matrix_type(uplow) | m, isuppz |
| LAPACK | dsyevd | dsyevd | 分割統治法 | matrix_type(uplow) | |

* いずれのルーチンも、入力パラメータ（必須）は、なし。
* 出力パラメータは、infoを除く。
* dsyevx, dsyevrはabstolをパラメータとしてとる。省略すると、最適な値が設定されるので、省略することを推奨。

### 疎行列ソルバについて
Anasaziのパラメータクラスに渡すパラメータ
* そのまま渡せる。
* 動的に型チェック
* Ansaziは解法ごとにクラスを定義している。これは、if文で場合分けしてポリモーフィズムを行うしかない。
* そのうち、これらのクラスのビルド・実行ができるかテストするクラスを作るかも。そのために、以下の文字列の配列を用意している。
  static const char* const anasazi_solvers[] = { "SimpleLOBPCG", "BlockKrylovSchur", "\
BlockDavidson" };

SLEPcの固有値ソルバ
http://slepc.upv.es/documentation/current/docs/manualpages/EPS/EPSType.html

備考：
* ソルバが使えるかどうかのテストも、Rokkoビルド時にCMakeの中で行った方が良いかも。

## parametersクラスの実装上のメモ
### mapの値に、stringではなくboost::Anyを用いた理由
* stringに変換して格納すると、floatとdouble、charとchar*の区別ができないため。

