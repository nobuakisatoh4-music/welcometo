# Flute Concerto 練習室

フルートコンチェルト（for orchestra, flute and virtual flutist）の練習用ウェブアプリです。
2026年12月16日 Theatre1010「Welcome to…」での上演に向けた、奏者向けの練習ページです。

## ページ

| ファイル | 内容 |
|---|---|
| `index.html` | 入口。前半・後半を選ぶ |
| `zenhan.html` | 前半 m.1〜71（A〜D）。オーケストラ・エレクトロニクスの音源＋クリック＋練習番号の声 |
| `kouhan.html` | 後半 m.72〜648（E〜HH）。パート別MIDI、パート譜の表示、オプションでオケ全体・エレクトロニクス |

## できること

- 練習番号・小節番号を選んで再生（初期設定は選んだ小節の2小節前から）
- クリック（練習番号の声つき／クリックだけ／なし）と音量
- テンポを50〜100%に落とす（音程はそのまま）、区間ループ
- 後半：自分のパートを選び「自分のパートだけ／自分のパート以外／全パート」
- 後半：パート譜を段単位で追従表示、段をタップしてそこから練習
- 後半：オプション「＋オケ全体」「＋エレクトロニクス」

## 仕組み

- 各ページは1つのHTMLファイルで完結しています（音源・MIDI・譜面画像をすべて埋め込み）。外部サーバーやビルドは不要です。
- 音はWeb Audio APIで鳴らしています。iPhone・Android・PCのブラウザで動きます。
- `manifest.webmanifest` と `sw.js` により、ホーム画面に追加してアプリのように使え、一度開いたページはオフラインでも使えます。

## 公開（GitHub Pages）

1. このフォルダの中身をリポジトリのルートに置いて push
2. リポジトリの Settings → Pages → Branch を `main` / `/ (root)` にして Save
3. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で開けます

`.github/workflows/pages.yml` を使う場合は、Settings → Pages → Source を「GitHub Actions」にしてください。

## 更新するとき

`zenhan.html` / `kouhan.html` を差し替えたら、`sw.js` の `CACHE` の名前（`fc-practice-v1` など）を1つ上げると、端末に残った古いページが確実に入れ替わります。
