## RokkoのPython Binding（by AICS 前田さん）の使い方

### 準備
PythonのMPIモジュールをpip等でインストール
```
sudo pip install mpi4py
```
モジュールの検索パスの設定
```
export PYTHONPATH=${PYTHONPATH}:${HOME}/materiapps/clang35/rokko-install/lib
```
上記のように、rokko.pyがある場所を指定している。

### サンプルプログラムの実行
```
python2.7 ./rokko_test_mpi.py
```
ipython-2.7を使っても良い。
