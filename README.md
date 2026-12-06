# ミュージックリストプレイヤー

MP3 / FLAC などの音楽ファイルをリストにして再生するWebアプリです。ホーム画面に追加すると、アプリのように使えます。

## GitHubに公開する手順(GitHub Pages)

1. GitHubで新しいリポジトリを作成します(例: `music-list-player`、Publicにします)。
2. 「Add file」→「Upload files」で、このフォルダの中身をすべてアップロードします。
   - `index.html` / `manifest.webmanifest` / `sw.js` / `icon-192.png` / `icon-512.png` / `icon-maskable-512.png` / `apple-touch-icon.png` / `README.md`
   - zipのまま上げるのではなく、解凍したファイルを、フォルダに入れずに直接アップロードします。
3. 「Settings」→「Pages」で、Sourceを「Deploy from a branch」、Branchを `main` / `(root)` にして保存します。
4. 数分後に `https://(ユーザー名).github.io/(リポジトリ名)/` で開けるようになります。

## ホーム画面に追加

- iPhone(Safari): 共有ボタン →「ホーム画面に追加」
- Android(Chrome): メニュー →「アプリをインストール」または「ホーム画面に追加」
- パソコン(Chrome / Edge): アドレスバー右のインストールアイコン

## メモ

- 追加した曲・背景・再生待ち・リスト・EQ設定は、その端末のブラウザ(IndexedDB)に保存されます。他の端末とは共有されません。
- 2回目以降は、オフラインでも起動できます。
