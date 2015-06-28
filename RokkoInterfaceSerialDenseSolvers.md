### 密行列ソルバについて

#### Eigen3
| Rokkoルーチン名 | 元々のルーチン名 | 解法 | 入力パラメータ（オプション） | 出力パラメータ |
|:---------|:------|:---------|:--------|:-------|:-------|
| eigen3（なし） | SelfAdjointEigensolver | QR法 | なし | なし |


#### LAPACK
| Rokkoルーチン名 | 元々のルーチン名 | 解法 | 入力パラメータ（オプション） | 出力パラメータ | 備考
|:---------|:------|:---------|:--------|:-------|:-------|
| lapack:dsyev lapack:qr | dsyev | QR法 | matrix_type(uplow) | |
| lapack:dsyevx | dsyevx | QR法/２分法 | upper_limit, lower_limit, abstol, matrix_type(uplow) | m, ifail | abstol>0のとき、２分法のみ, abstol<0のとき、QR法+2分法
| lapack:bisection | dsyevx | ２分法 | upper_limit, lower_limit, abstol, matrix_type(uplow) | m, ifail |
| lapack:dsyevr lapack:mr3 | dsyevr | MR3法 | upper_limit, lower_limit, abstol, matrix_type(uplow) | m, isuppz |
| lapack:dsyevd lapack:dc | dsyevd | 分割統治法 | matrix_type(uplow) | |

* いずれのルーチンも、固有値のみ、固有値・固有ベクトルを選べる。
* いずれのルーチンも、必須の入力パラメータは、固有値、（求める場合）固有値ベクトル。
* 出力パラメータは、infoを除く。
* dsyevx, dsyevrはabstolをパラメータとしてとる。省略すると、最適な値が設定されるので、省略することを推奨。

#### 共通の入力パラメータ
| Rokkoのパラメータ名 | LAPACKのパラメータ名 | 型 | 意味 |
|:---------|:------|:---------|:--------|:-------|:-------|
| matrix_type | uplow | char | 上三角と下三角のうちどちらが読まれるか
| abstol | abstol | double | 
| upper_limit | iu | int |
|             | vu | double |
| lower_limit | il | int |
|             | vl | double |
| verbose     | なし | bool | Rokko側で用意した表示ルーチン。ソルバに設定した入力パラメータ、エラーの詳細を表示。
* 何も指定しない場合、全固有値（またはベクトルも）求める。
* `upper_limit`と`lower_limit'の型は同じである必要がある。
