# RokkoのPython Binding

## pybind11

* `PYBIND11_PYTHON_VERSION`でPythonのバージョンを指定できる。

```
cmake .. -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_C_COMPILER=clang -DCMAKE_BUILD_TYPE=Debug -DPYBIND11_PYTHON_VERSION=3.6
```




##（by AICS 前田さん）の使い方

### 準備
PythonのMPIモジュールをpip等でインストール
```
sudo pip install mpi4py
```
モジュールの検索パスの設定
```
export PYTHONPATH=${PYTHONPATH}:${HOME}/rokko-install/lib
```
Rokkoのインストールディレクトリにrokko.pyがある。

### サンプルプログラムの実行
Python Bindingを用いたサンプルプログラムは、Rokkoのリポジトリ（ソースコード）のsample_pythonディレクトリにある。
```
cd ~/development/rokko/sample_python
python2.7 ./rokko_test_mpi.py
```
上記の他、ipython-2.7を使って、実行しても良い。