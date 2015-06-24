## Gitの使い方

### 不要になったブランチを消す
*ローカルブランチ*
```
git branch --delete branchname
```

*リモートブランチ*
```
git push --delete origin branchname
```

### mergeコミットのログだけを見る
```
git log --oneline --abbrev-commit --merges
```

### 以前のファイルの内容を見る
```
git cat-file -p ブランチ名:ファイルパス名
```
