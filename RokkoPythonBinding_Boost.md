# （古い情報）Boost.Pythonを用いたバインディングの使い方

（by AICS 前田さん）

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
