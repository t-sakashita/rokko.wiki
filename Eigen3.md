## Eigen3

Storage orderについて
http://eigen.tuxfamily.org/dox/group__TopicStorageOrders.html

### leading dimensionについて
* Mapクラスで指定するStrideがそれに当たる。http://eigen.tuxfamily.org/dox/classEigen_1_1Stride.html
* Matrixクラスでは、指定できない。MaxRows_はまた別物
  http://eigen.tuxfamily.org/dox/classEigen_1_1Matrix.html

以下はまだ必要がないため、行っていない。
localized_matrix
* には、まだleading dimensionは指定できるようになっていない。
distribured_matrix
* は、ただの配列であって、Eigen3のMatrix型を使っていない。Eigen3を使うようにする？Map型のstrideを使って、EigenExaのldimと異なるldaを実現する？


### Ref
http://eigen.tuxfamily.org/dox/classEigen_1_1Ref.html