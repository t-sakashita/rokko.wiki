## Boostのインストール

### sekirei@物性研

解凍
```
tar xvf boost_1_60_0.tar.bz2
```

```
bash bootstrap.sh
./b2 toolset=intel install --prefix=$WORK/materiapps/boost
```

MateriAppsInstallerを使う方が良いかも。
https://github.com/wistaria/MateriAppsInstaller
