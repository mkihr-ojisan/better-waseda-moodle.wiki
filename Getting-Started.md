Better Waseda Moodleの開発を手伝いたい？ありがとうねぇ！

## 環境構築
バージョン16.13.2(.node-versionに書いてあるバージョン)のNode.jsがインストールされている必要があります。

クローンしたらまず依存ライブラリなどをインストールしてください。
```console
$ npm i
```

## デバッグビルド
`VENDOR`を`firefox`、`chrome`、`opera`、`edge`のいずれかに置き換えて実行します。出力先は`dist/VENDOR`ディレクトリ。
```console
$ npm run dev VENDOR
```

## リリースビルド
`VENDOR`を`firefox`、`chrome`、`opera`、`edge`のいずれかに置き換えて実行します。`dist/VENDOR`に出力され、それをZIPに固めたものが`packages`ディレクトリに生成されます。
```console
$ npm run build VENDOR
```

