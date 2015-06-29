## Eigen3の備忘録

### Storage-orderについて
Storage order(row-major, col-major)について
http://eigen.tuxfamily.org/dox/group__TopicStorageOrders.html

### leading dimensionの導入の是非
* Mapクラスでは、Strideがそれに当たる。
  http://eigen.tuxfamily.org/dox/classEigen_1_1Stride.html
* Matrixクラスでは、指定できない。MaxRows_はまた別物。
  http://eigen.tuxfamily.org/dox/classEigen_1_1Matrix.html

*localized_matrixクラス*
* 今の実装では、leading dimensionを指定できるようになっていない。
* LAPACKはleading dimensionを指定できる。
* Eigen3では、StrideパラメータがあるMapクラスを使う必要あり。

*distribured_matrixクラス*
* 今の実装は、ただの配列であって、Eigen3のMatrix型を使っていない。
* Eigen3を使うようにする？
* Eigen3の行列を使えば、各プロセスごとの行列成分の表示にEigen::Matrixのストリームを援用できる。表示フォーマットの整形に便利。
* MapクラスのStrideを使って、EigenExaのように、ldimと異なるldaを実現する？

### Ref
http://eigen.tuxfamily.org/dox/classEigen_1_1Ref.html