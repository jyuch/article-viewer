# article-viewer

## 概要
`article‑viewer` は Rust で実装された静的サイトジェネレータです。  
指定した入力ディレクトリ以下にある画像ファイル（`.avif`, `.jpg`, `.png`）を元に、カテゴリ・記事ごとの HTML ページを自動生成します。テンプレートエンジンには **Askama** を使用し、コマンドライン引数は **clap** でパースしています。

## 必要環境
- Rust ツールチェーン（`rustc`, `cargo`）  
  *推奨バージョン: 1.70 以上*  
- Windows 11 (本リポジトリは Windows 環境での動作を前提としています)

## ビルド & 実行手順

### ビルド
```sh
cargo build --release
```
`target/release/article-viewer.exe` が生成されます。

### 実行例
```sh
# <input_dir> は画像を格納したディレクトリへのパスです
cargo run -- <input_dir>
```
実行すると、以下の構造で HTML ファイルが作成されます。
```
<input_dir>/
├─ index.html               ← カテゴリ一覧ページ
├─ <category>/              ← 各カテゴリフォルダ
│   ├─ index.html           ← そのカテゴリ内の記事一覧
│   └─ <article>/           ← 記事フォルダ
│       ├─ index.html       ← 画像一覧ページ（記事ページ）
│       └─ <image files>    ← 元画像ファイル
```

## 入力ディレクトリ構造
`<input_dir>` の中身は次のように配置してください。

```
<input_dir>/
├─ <category_1>/                # カテゴリ名（例: nature）
│   ├─ <article_1>/             # 記事名（例: sunrise）
│   │   ├─ image1.jpg
│   │   └─ image2.png
│   └─ <article_2>/ ...
└─ <category_2>/ ...
```

- **カテゴリ** は任意の文字列で構いません。  
- **記事** も同様に自由な名前で構いませんが、ディレクトリ名がそのまま URL の一部になります。

## テンプレートファイル概要

| ファイル | 説明 |
|----------|------|
| `templates/index.html` | カテゴリ一覧を表示するトップページ。 `<ul>` 内で `{% for category in categories %}` を使い、各カテゴリへのリンク (`./{{ category }}/`) を生成します。 |
| `templates/category.html` | 選択されたカテゴリ内の **記事** 一覧ページ。 `{% for article in articles %}` で記事名とリンク (`./{{ article }}/`) を出力します。 |
| `templates/article.html` | 記事ページ。画像ファイル（`pages`）をループし、 `<img loading="lazy" src="./{{ page }}">` として表示します。 |

各テンプレートは HTML5 構文で書かれ、画像はレスポンシブに表示されるよう CSS が組み込まれています。

## コードの主要構成要素

- **CLI 引数**: `Cli` 構造体 (`clap::Parser`) により入力ディレクトリを取得。  
- **テンプレート構造体**: `Index`, `Category`, `Article` はそれぞれ `askama::Template` を実装し、対応するテンプレートファイルにデータを渡す。  
- **ディレクトリ走査**: `scan_dir` がサブディレクトリ名（カテゴリ・記事）を取得し、`scan_file` が対象拡張子の画像ファイル名を取得。  
- **HTML 出力**: `write` 関数で生成した HTML を指定パスに書き込み。

## 実行例

```sh
# ディレクトリ構造例
photos/
├─ nature/
│   ├─ sunrise/
│   │   ├─ img1.jpg
│   │   └─ img2.png
│   └─ forest/
│       └─ tree.avif
└─ city/
    └─ skyline/
        ├─ sky1.jpg
        └─ sky2.png

# コマンド実行
cargo run -- photos
```

生成される `photos/index.html` は以下のようになります（抜粋）:

```html
<ul>
  <li><a href="./nature/">nature</a></li>
  <li><a href="./city/">city</a></li>
</ul>
```

各カテゴリ・記事ページも同様に自動生成され、画像は遅延ロード (`loading="lazy"`) が設定されています。

## 注意点

- 入力ディレクトリ内の **サブディレクトリ階層は必ず 2 層**（カテゴリ → 記事）である必要があります。  
- 対応画像拡張子は `avif`, `jpg`, `png` のみです。その他のファイルは無視されます。  
- 出力先は入力ディレクトリと同じ場所に生成されるため、元データが上書きされないことを確認してください。
