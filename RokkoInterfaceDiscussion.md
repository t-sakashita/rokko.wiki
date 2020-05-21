## Rokkoのインターフェースの検討

* [固有値ソルバに渡すパラメータ](RokkoParametersToSolvers)

* [密行列（逐次版）](RokkoInterfaceSerialDenseSolvers)
* [密行列（MPI並列版）](RokkoInterfaceParallelDenseSolvers)
* [疎行列](RokkoInterfaceSparseSolvers)
  * [Matfree](RokkoInterfaceSparseSolversMatfree)
  * CRS
    * [任意のMPIコミュニケータ](RokkoInterfaceSparseSolversArbitratyMPICommnunicator)
  * [mapping_1dの設計のやり直し](Redesign_mapping_1d)


## Rokkoのラッパー実装の検討

* [密行列（逐次版）](RokkoWrapperSerialDenseSolvers)
* [密行列（MPI並列版）](RokkoWrapperParallelDenseSolvers)
* [疎行列](RokkoWrapperSparseSolvers)

* [internal wrappersの階層](RokkoInternalwrappers)

* [添字の食い違いの問題](IndicesProblems)

## 分散行列のリファクタリング
* [密行列（MPI並列版）](RokkoRefactorMPIDenseSolvers)

## parametersクラス全般
* [parametersクラスについてのメモ](RokkoParameterClass)

## Fortran binding
* [Fortran Binding作成上のメモ](RokkoFortranBindingTips)
* [モジュール化の方針](RokkoFortranModule)
* [Fortran関数のオーバーロードの方針](RokkoFortranFunctionOverload)
* [Fortran配列をC言語に渡す方法](RokkoFortranBindingArray)

## Python binding
* [Pythonバインディングの実装方法（pybind11を使用）](PythonBinding_by_pybind11)
