# Typst履歴書テンプレート

![PDF](https://img.shields.io/badge/Resume-PDF-blue)

## これは何？

[Typst](https://typst.app/)で履歴書のテンプレートを作成しました。
履歴書は[こちら](/main.pdf)をご覧ください。
自由に改変、利用してもいいです。
何かの規約とかに則って作っているわけではないので、おかしな点があればご指摘ください！

## Typst Universe から使う

このテンプレートは [Typst Universe](https://typst.app/universe/package/cv-nikudanngo/) に `cv-nikudanngo` として公開されています（[登録 PR #5524](https://github.com/typst/packages/pull/5524)）。リポジトリをクローンせずに使えます。

### 新しく履歴書を作る

Typst CLI では、入力例付きのプロジェクトを次のコマンドで作成できます。

```bash
typst init @preview/cv-nikudanngo:0.1.0 my-resume
cd my-resume
typst compile main.typ
```

`main.pdf` が生成されます。Typst Universe 版には日本語フォントが同梱されていないため、日本語が欠ける場合は [Noto Serif JP](https://fonts.google.com/noto/specimen/Noto+Serif+JP) などをインストールしてください。

Web アプリで使う場合は、Typst Universe のページで **Create project in app** を選んでください。

### 既存の Typst ファイルで使う

```typ
#import "@preview/cv-nikudanngo:0.1.0": 履歴書
```

インポートした `履歴書` は `#show: 履歴書.with(...)` で適用できます。引数の例は [Typst Universe の使い方](https://typst.app/universe/package/cv-nikudanngo/) を参照してください。

### 証明写真を入れる

Typst Universe 版の `0.1.0` で証明写真を入れる場合は、`photo.png` を `main.typ` と同じフォルダに置き、`履歴書.with(...)` の中で `写真: read("photo.png", encoding: none),` と指定してください。公開サンプルの `写真: "photo.png",` のままだと、パッケージ側のフォルダを探すため画像が見つかりません。

## このリポジトリをクローンして使う

1. `main.typ` を編集する（氏名・住所・学歴・職歴など）
2. 同梱フォントを指定してコンパイルする（`--font-path` が必要です）

```bash
typst compile --font-path fonts main.typ
```

`学歴` / `職歴` / `資格` は `(年, 月, 内容)` の配列で書きます。見出し行・空行・「以上」、1枚目/2枚目への分割は `template.typ` 側が行います。行数の上限は `main.typ` のコメントを参照してください。

```typ
#import "template.typ": 履歴書

#show: 履歴書.with(
  姓: "履歴書",
  名: "太郎",
  学歴: (
    (年: "平成30", 月: "4", 内容: "〇〇大学 入学"),
  ),
  職歴: (
    (年: "令和6", 月: "4", 内容: "株式会社〇〇 入社"),
  ),
  // ...
)
```

`fonts/` には [Noto Serif JP](https://fonts.google.com/noto/specimen/Noto+Serif+JP) / [Noto Sans JP](https://fonts.google.com/noto/specimen/Noto+Sans+JP) を同梱しています（[SIL Open Font License 1.1](https://scripts.sil.org/OFL)。ライセンス全文は `fonts/OFL-*.txt`）。  
`--font-path fonts` を付けないと `unknown font family: noto serif jp` になり、日本語フォントが使われません。

## 参考にした書式

[rireki-style](https://github.com/shigio/rireki-style)

[doda履歴書テンプレート](https://doda.jp/guide/rireki/template/)
