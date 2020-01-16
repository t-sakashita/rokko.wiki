# mapping_1dの設計のやり直し

local_offset_の廃止

```c++
  void eigenvector(int k, distributed_vector<double>& vec) const {
    vec.initialize(dimension_, offset_local_, offset_local_ + num_local_rows_);
    eigenvector(k, vec.get_storage());
  }
```

rokko::distributed_vectorでは、rokko::skel::mapping_1dを継承するか、メンバとするか？

以下のみが未定義のdistributed_mfree_defaultを用いることを推奨する。
```c++
  virtual void multiply(const double *const x, double *const y) const = 0;
```

## CRSとmfreeとで共通化することの是非

同じ基底クラスを継承することで共通化する。
すると、diagonalize関数にmapping_1dを誤って与えたときに、mfreeと解釈されてしまう。

以下を共通化できないか？
* rokko/distributed_mfree_c.cpp
* rokko/distributed_mfree_f.cpp

Pythonバインディングにおいても、`op.dim, op.num_local_rows`を渡さなくて良いようにする。
```python
mat = distributed_mfree(op.multiply, op.dim, op.num_local_rows)
```

PythonでC++で書いたクラスを継承する。
dimやnum_local_rowsを親クラスのプロパティとして読み出せるようにできるか？

