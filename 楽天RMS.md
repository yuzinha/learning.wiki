楽天RMS意外に構築難しい！（クセがある！）

- [RMS](https://www.cyber-records.co.jp/blog/category/rakuten/rms/)
- [楽天市場でWEBデザインの参考にしたいECサイト | aekana](http://design.aekana.com/blog/ec-design-rakuten)
- [\[基本情報設定\] R-Storefrontで利用できないHTMLタグ一覧](https://mainmenu.rms.rakuten.co.jp/auth/index.phtml?params=navi/shop-setting/01_023.html&s=&param2=0)

## 特に注意すべき点

- 画像はjpgもしくはgifのみ。（pngやsvgは使えない）
- CSSはインラインで記述。（外部ファイル不可）
- 文字数制限あり。
- スマホのプレビューはできない。（本番公開しないと確認できない）

***

- モダンなCSSで書こうとすると文字数を超えるのでそこにこだわりすぎない。
- 画像は楽天のシステム上にアップしてフルパスでアクセスするので画像パスが長くなる。それで文字数を食うので注意。
- 画像ファイル名、CSSのクラス名もなるべく短くして文字数を節約する。
- スマホは制限の厳しいガラケーコーディングと心得る。
