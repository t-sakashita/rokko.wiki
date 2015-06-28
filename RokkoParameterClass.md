## parametersクラスの実装上のメモ

### mapの値に、stringではなくboost::Anyを用いた理由
* `string`に変換して格納すると、`float`と`double`、`char`と`char*`の区別ができないため。
