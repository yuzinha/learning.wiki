- [Macでローカルサーバー構築あれこれ](https://qiita.com/YuukiWatanabe/items/f89fe047ace61d2d2b45)
- [前編【コマンド不要】XAMMPもMAMPも使わない！ローカル開発環境はdockerで構築してみよう！ | ヤッテキュー！](https://yatteq.com/localdev-docker)
- [(後編) XAMMPもMAMPも使わない！ローカル開発環境はdockerで構築してみよう！DAMPでラクラク構築の巻 | ヤッテキュー！](https://yatteq.com/localdev-docker02)
- [【XAMPPもMAMPも不要！】Macで複数のローカルサーバ（バーチャルホスト）を立てる方法 | Web | マイホームブログ | Web屋の芝生DIY](https://web-diy.jp/2017/09/170915_01/)
- MAMP
- Local by Flywheel

## htmlでPHPを動かす
/etc/httpd/conf/httpd.confの中に

`<IfModule mime_module>`
   `AddType application/x-httpd-php .html`
`</IfModule>`

を追記する