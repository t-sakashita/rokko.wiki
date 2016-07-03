## Fortran関数のオーバーロードの方針

以下のように、とinterface構文の中に、`module procedure`を列挙する。
https://gist.github.com/t-sakashita/8cfd3f85277959f63ef560db2bfd02a5

`interface`構文に入れる外部副プログラムをオーバーロードする際には、モジュールプロシージャではないので、単に`procedure`とする。

Fortranには、階層的な名前空間がない。
オーバーロードした名前は、通常の関数名として使用できない。

オーバーロードを使って、できるだけ関数名は短く綴るが、ユーザが使いそうな関数名となることは避けたい。
そこで、一律に、接頭辞として`rokko_`を付けることにした。
* `parameters`ではなく、`rokko_parameters`と名付ける。
* `construct`は使わず、`rokko_construct`と名付ける。

## Fortran2008が普及した後に検討
* コンストラクタのような書き方
* finalizeを自動で呼び出す。

