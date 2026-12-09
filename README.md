# 作業ノート 総一覧（GitHub Pages テンプレート）

複数の作業ノート（単一HTMLファイル）をタブで切り替えて閲覧できる静的ポータルサイトである．

## ディレクトリ構成

```text
.
├── index.html                 # タブ切り替えポータル本体
├── notes-config.js            # タブ・一覧カードの設定ファイル
├── .nojekyll                  # GitHub Pages 静的配信用設定
├── README.md
└── notes/                     # 各作業ノートの HTML ファイル格納先
    ├── S-230_Cygnus_F&D.html
    ├── S-220_ADler_F&D.html
    └── BBB.html
```

## GitHub Pages での公開手順

1. GitHub 上で新しいリポジトリを作成する（Public または GitHub Pro/Team 等の Pages 対応リポジトリ）．
2. このフォルダ内の全ファイルをリポジトリのルートにアップロード（push）する．
3. リポジトリの **Settings** → **Pages** を開く．
4. **Build and deployment** の **Source** で `Deploy from a branch` を選択し，Branch に `main`（フォルダは `/ (root)`）を指定して **Save** する．
5. 数分後に発行される `https://<ユーザー名>.github.io/<リポジトリ名>/` にアクセスする．

## 新しい作業ノートを追加する方法

1. 追加したい作業ノート HTML（例: `S-240_New.html`）を `notes/` フォルダに入れる．
2. `notes-config.js` の `window.WORKNOTES_CONFIG` 配列に1件追加する．

```js
{
  "id": "s240",
  "tabLabel": "S-240 New",
  "title": "S-240 作業ノート",
  "subtitle": "Frame & Drive section（全30ページ・閲覧専用）",
  "tag": "F&D",
  "pages": 30,
  "keywords": ["キーワード1", "キーワード2"],
  "file": "notes/S-240_New.html"
}
```

3. 変更をコミット・プッシュすると，自動でタブと総一覧カードに反映される．
