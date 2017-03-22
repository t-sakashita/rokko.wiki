## Linuxコマンド

コマンドのインストール
* [FX100へのインストール](wiki/CommandInstallFX100)

### ファイルの中の文字列の一斉置換
```
find . -type d -name '.git' -prune -o -type f -print > ~/Downloads/file.txt | xargs sed -i "" 's/parallel_dense_solver/parallel_dense_ev/g'
```

### ファイル名の一斉置換
```
for f in `find . -name "parallel_dense_solver*"`; do ; mv $f ${f/parallel_dense_solver/parallel_dense_ev} ; done
```