# 開発者向け情報

## Git関連
* [Gitコマンドの省略法](GitOmit)


* [Eigen3](RokkoDeveloperEigen3)

## Trilinos

###ドキュメント(Doxygen)生成方法
```
cd trilinos-11.10.2-Source/doc
./build_docs.pl
```
trilinos-11.10.2-Source/doc/htmlに作成されるindex.htmlをブラウザで開く。  
Epetraのドキュメントは、なぜか生成できない。
## ドキュメント関連
### ドキュメントのWebからの閲覧
http://trilinos.org/docs/r11.10/packages/epetra/doc/html/index.html  
上記のように、trilinos.orgでアクセスできる。  
なお、Google検索で出てくる昔のサーバtrilinos.sandia.govは死んでいる。

## ビルド方法
### 全部コンパイルせずに，make installする
sampleやtestのビルドには時間がかかる。  
インストールだけやりたい場合に先に行いたい場合には、以下を使う。
```
make install/fast
```

