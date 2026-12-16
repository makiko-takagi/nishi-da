# ニシダ（西洋建築史タイピング）

## 中身
- `index.html` … 3D版（開くとすぐコース選択。`three.min.js` とBGM 3曲も同じ階層）
- `2d/` … 2D版（`index.html`、BGM 3曲）。3D版のコース選択画面の下にリンクあり
- `fonts/` … BIZ UDPゴシック／BIZ UDゴシック（SIL Open Font License。`LICENSE-BIZ-UDGothic.txt`）

three.js (r128, MITライセンス) とフォントは同梱済みで、外部のCDNには何も読みに行きません。

## GitHub Pages に上げる手順
1. GitHub で新しいリポジトリを作る（例: `nishida`）。
2. このフォルダの中身（`index.html`、`three.min.js`、MP3が3つ、`2d/`、`fonts/`、`README.md`）をそのままアップロードする。
3. リポジトリの Settings → Pages → Branch を `main` / `/(root)` にして保存する。
4. 数分後、`https://<ユーザー名>.github.io/nishida/` で開ける。

## 見た目を変えるには
各 `index.html` の先頭近くにある `:root{ ... }` の中が配色とフォントの設定です。
- `--paper`（背景）、`--sheet`（カードの地）、`--ink`（文字と線）、`--glass`（強調色）、`--stone`／`--stone2`（2D版の石）
- 3D版の石・屋根・窓の色は、`const COL={...}` の行にあります。

## 記録について
自己ベストと用語辞典の「打った回数」は、ブラウザごと・サイトごとに保存されます。

## 音楽
BGM：甘茶の音楽工房（クリスマスのオルガン／シンプルスタイル／セビーリャの砦）
利用規約：https://amachamusic.chagasi.com/terms.html
MP3を単体で再配布することは規約で禁止されています。このリポジトリから音源だけを取り出して配らないでください。
