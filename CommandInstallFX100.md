# FX100のフロントエンドへのコマンドのインストール

## agコマンド

http://blog.sojiro.me/blog/2014/08/25/howto-install-ag-in-amazon-linux-ami/

* ダウンロード
```
git clone https://github.com/ggreer/the_silver_searcher
```

* ビルド
```
cd the_silver_searcher
mkdir installed
bash ./build.sh --prefix="$PWD/installed"
```

* インストール
```
make install
```

