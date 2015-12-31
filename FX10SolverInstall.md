## 固有値ソルバのインストール for FX10（物性研maki）

CMake, Boostの環境変数を設定
```
source /global/app/materiapps/tool/env.sh
```

/homeの容量を節約するために、/workを使う。
```
export PREFIX_ROKKO=$WORK/materiapps
export SOURCE_DIR=$WORK/source
export BUILD_DIR=$WORK/build
bash fx10.sh
```