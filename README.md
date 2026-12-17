# Hammer.js 実行時エラーの解決方法

Ignite UI for Angular の IgxGrid を表示するアプリケーションで、Hammer.js の参照を追加して、実行時エラー `ReferenceError: Hammer is not defined` を解決するサンプルです。
Ignite UI for Angular のこの版 (7.3.20) は、タッチジェスチャのために Hammer.js を利用します。
そのため、`hammerjs` パッケージをインストールして、アプリケーションの先頭で `import 'hammerjs';` を実行しておく必要があります。

詳しい解説は、KB 記事「[Hammer.js 実行時エラーの解決方法](https://kb.jp.infragistics.com/?p=3097)」を参照してください。

このサンプルは、記事の作成時点の版 (Angular 7、Ignite UI for Angular 7.3.20) のまま保存してあります。

## ポイント

- [src/main.ts](src/main.ts): 先頭の `import 'hammerjs';` で Hammer.js を読み込んでいます。
- [package.json](package.json): 依存関係に `hammerjs` と `@types/hammerjs` を追加しています。
- [src/app/app.component.html](src/app/app.component.html): Hammer.js を必要とする IgxGrid を配置しています。

## 実行方法

Node.js と npm が必要です。`package.json` の `scripts` にある `npm start` で実行できます。

```powershell
npm install
npm start
```

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
