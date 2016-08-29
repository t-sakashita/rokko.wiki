## CMakeのTips

findpackageのデバッグ
```
-DCMAKE_FIND_DEBUG_MODE=1
```


### Ctest
エラーが起こったテストのみ実行結果を表示する。
```
ctest --output-on-failure
```

参考：http://qiita.com/mrk_21/items/25ee7f00cebb9934b472
