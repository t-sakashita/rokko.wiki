## Fortran関数のオーバーロードの方針

以下のように、とinterface構文の中に、`module procedure`を列挙する。
https://gist.github.com/t-sakashita/8cfd3f85277959f63ef560db2bfd02a5

`interface`構文に入れる外部副プログラムをオーバーロードする際には、モジュールプロシージャではないので、単に`procedure`とする。
