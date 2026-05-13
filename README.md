# Markdown Viewer

Markdown ファイルを、ちゃんと読むためのシングルファイル HTML ツールです。
インストール不要、サーバー不要、ビルド不要、依存関係もゼロ。HTML を開いて、`.md` ファイルを放りこむだけ。

A single-file HTML tool for actually reading Markdown.
No installation, no server, no build step, no dependencies. Open the HTML, drop in a `.md` file, and read.

Markdown にも、たまには良い椅子とコーヒーくらい、用意してあげましょう。

Because even Markdown deserves a comfortable chair and a decent cup of coffee.

---

## なぜ作ったのか / Why this exists

### 日本語

Markdown というのは、書くぶんには気持ちのいいフォーマットです。問題が起きるのは、書き終えたあとです。

`.md` ファイルをテキストエディタで開くと、`#` や `**` や `>` といった記号が本文のなかに散らばっていて、「読む」気分にはなかなかなれません。GitHub に push すれば綺麗に表示してくれますが、読みたいだけのために push するのは少々大袈裟です。VS Code のプレビューも便利ですが、開いた瞬間、なんとなく開発者の机に座らされている気分になります。

ただ読みたい。それだけ。意外と、その「それだけ」を叶えてくれる道具が見当たらなかったので作りました。たぶん、それだけの話です。

### English

Markdown is delightful to write. The trouble starts afterwards.

Open a `.md` file in a text editor and you are met with a thicket of `#`, `**`, and `>` symbols woven through the body — fine for editing, less fine for the act of reading. GitHub renders Markdown beautifully, but pushing a file just to read it feels like overkill. VS Code's preview works, though it still feels a bit like sitting down at a developer's desk.

Sometimes you just want to read. This tool exists for that. That is mostly all it does.

---

## できること / Features

### 日本語

- 単一 HTML ファイルで完結します。外部 CDN は一切呼びません（そもそも呼ぶ相手がいません）
- ローカルの `.md` ファイルを、ボタンから選ぶか、ドラッグ＆ドロップで読み込めます
- 本文は Serif 系の書体（Iowan Old Style、Palatino、Noto Serif JP、游明朝）で、文書らしい姿で表示されます
- ライトモードとダークモードを切り替えられます。初回は OS の設定を見て、2回目以降は前回の選択を覚えています（localStorage に保存します。クッキーは使っていません）
- リーダー幅を 680px から 1040px のあいだでスライダ調整できます。読みやすい行長は、わりと人それぞれだからです
- 文字数、見出しの数、推定読了時間を表示します。読了時間はあくまで目安なので、出退勤管理には使わないでください
- ソース表示をオンにすると、Markdown の原文を直接編集できます。書き換えると約 180 ミリ秒の遅延でプレビューが更新されます
- 印刷ボタンを押すと、ツールバーやサイドバーが消え、紙にしても綺麗に収まるレイアウトに切り替わります
- フロントマター（`---` で囲んだ YAML 風のメタ情報）にも対応しています。タイトルや著者などが、それらしく整列して表示されます
- 一般的な Markdown 記法（見出し、段落、表、引用、コードブロック、リスト、リンク、画像、強調、取り消し線、水平線）に一通り対応しています

### English

- Runs as a single HTML file, with no external CDN calls (there is no one to call)
- Loads local `.md` files via button or drag-and-drop
- Renders body text in serif typography (Iowan Old Style, Palatino, Noto Serif JP, Yu Mincho) for a proper document feel
- Light and dark modes, with OS preference detection on first load and localStorage persistence afterwards (no cookies were consulted)
- Adjustable reader width slider, 680px to 1040px, because comfortable line length is a personal matter
- Character count, heading count, and estimated reading time. The reading time is a rough guess, not a contractual obligation
- Optional source view with live preview (~180ms debounce). Edit the Markdown and watch it update
- Print mode that strips sidebar and toolbar, producing something you can actually print
- Front matter support (YAML-style `---` blocks render as a tidy metadata panel)
- The usual Markdown vocabulary: headings, paragraphs, tables, blockquotes, fenced code blocks, lists, links, images, emphasis, strikethrough, horizontal rules

---

## ほかのツールとの違い / How this compares

### 日本語

Markdown を表示するツールは世のなかにたくさんあります。Dillinger や StackEdit のようなオンラインエディタ、Chrome や Firefox の拡張機能、mdview のようなデスクトップアプリ、VS Code の標準プレビュー、marked.js や markdown-it を同梱した「単一HTML」ツール。それぞれに長所があり、本ツールは機能の数では到底勝てません。

そのうえで、このツールにしかない（と思われる）特徴がいくつかあります。

#### 依存関係が、本当の意味でゼロ

「単一HTMLファイル」を謳うツールのほとんどは、よく見ると HTML のなかに marked、markdown-it、DOMPurify、Highlight.js といったライブラリを同梱しています。本ツールは Markdown パーサーまで自前で書いたため、外部ライブラリは一切ありません。USB に入れて隔離PCに持ち込んでも、ネットが死んでも、10年経っても、HTMLファイルさえあれば動きます。たぶん。

#### 「読む」体験に振り切っている

ほとんどの競合は「エディタ」が主役で、プレビューはおまけです。本ツールはその逆で、本文を Serif 系の書体で組み、リーダー幅のスライダや印刷専用レイアウトを備え、「文書として読む」ことを中心に据えています。書く道具はもう世のなかに溢れているので、読む側に振り切ってみました。

#### インストールも権限も要らない

拡張機能はインストールとファイルアクセス許可、デスクトップアプリはインストールとOS依存、オンラインサービスはアップロード（と、それにともなう心理的抵抗）、VS Code はそもそも開発環境。本ツールはそのいずれにも当てはまりません。社用PCで拡張機能のインストールができない、社外との通信が制限されている、といった少々シビアな環境でも動きます。

#### プライバシーが、設計ではなく構造で守られている

「データを送信しません」と謳うツールは多いのですが、よく見ると Google Fonts を読みに行っていたり、CDN を叩いていたり、必ずしも「外部と一切通信していない」とは言い切れない場合があります。本ツールは、そもそも外部リソースを参照していません。送信先がないので、送信のしようがない。もっとも信頼できる種類の安全性です。

#### 日本語の読了時間も、ちゃんと計算する

地味なポイントですが、読了時間を日本語（650字/分）と英語（220語/分）の両方で見積もり、長いほうを採用しています。英語圏のツールの多くは「単語数 ÷ 220」しか見ていないので、日本語の文書だと「0 min」と表示されたりします。本ツールでは、そういうことは起きないはずです。

#### 機能の数では負けます

念のために書いておくと、Mermaid 図、KaTeX による数式、シンタックスハイライト、タスクリスト、脚注、自動リロード、目次の自動生成、PDF/Word エクスポート、ファイル横断検索、これらは一切ありません。高機能なツールと並べれば、機能の絶対量では完敗します。

要するに、「Mermaid も KaTeX も要らない、Google Fonts すら読みに行ってほしくない、ただ Markdown を綺麗に読みたい」という、わりと狭いニッチを狙った道具です。市場はたぶん広くありませんが、この方向性が刺さる人にとっては、ほかにあまり選択肢のない一本になっているはずです。

### English

There is no shortage of tools for viewing Markdown. Online editors like Dillinger and StackEdit, browser extensions for Chrome and Firefox, desktop apps like mdview, the built-in preview in VS Code, and various "single-file HTML" tools that bundle marked.js or markdown-it. Each has its strengths, and this tool does not try to compete on feature count.

That said, there are a few things this tool seems to offer that the others do not.

#### Zero dependencies, for real

Most tools billed as "single-file HTML" actually bundle marked, markdown-it, DOMPurify, or Highlight.js inside the HTML. This tool ships with a hand-rolled Markdown parser, so there is no external library at all. Put it on a USB stick, take it to an air-gapped PC, lose the internet, wait ten years — as long as the file exists, it works. Probably.

#### Built for reading, not editing

Most competitors are editors first, with preview as a side dish. This tool is the reverse: serif body type, a reader-width slider, a dedicated print layout, all aimed at the act of reading. The world already has plenty of tools for writing Markdown; this one is for the other side of the desk.

#### No install, no permissions

Extensions require install plus file-access permission, desktop apps require install and depend on the OS, online services require upload (and the discomfort that goes with it), and VS Code requires a dev environment. This tool requires none of those. It runs even on locked-down work machines where extensions cannot be installed.

#### Privacy by structure, not promise

Many tools say "your data is not uploaded," yet quietly pull Google Fonts, fetch from a CDN, or otherwise reach the outside world. This tool fetches nothing. There is no upload because there is nowhere to upload to. Arguably the most reliable form of privacy.

#### Bilingual reading-time estimation

A small touch, but reading time is calculated using both 650 characters/min (Japanese) and 220 words/min (English), and the longer of the two is used. Many English-centric tools just divide word count by 220 and end up showing "0 min" for Japanese documents. That should not happen here.

#### On feature count, this tool loses

For the record, Mermaid diagrams, KaTeX math, syntax highlighting, task lists, footnotes, auto-reload, automatic table of contents, PDF/Word export, and cross-file search are all absent. Against the heavyweight tools, the feature count is a clean loss.

In short, this tool aims at a fairly narrow niche: "I do not need Mermaid or KaTeX, I do not even want Google Fonts to be fetched, I just want to read Markdown cleanly." The market is probably small, but for people who fit that description, there does not seem to be much else around.

---

## 自前パーサについて / On the homemade parser

### 日本語

世のなかには marked.js や markdown-it といった、優秀な Markdown パーサがすでにあります。本ツールはそれらを使わず、同じ HTML ファイルのなかに手書きで実装しました。

理由は単純で、外部依存をゼロにしたかったからです。HTML ファイル一枚で完結している状態は、思いのほか気分のよいものです。CDN が落ちても、ネットがなくても、5年後でも10年後でも、ファイルさえあれば動きます。

ただし、自前で書いた以上、GitHub Flavored Markdown の隅々まで完璧に再現しているとは言えません。実装の目標は「だいたい読める」であって、「完全互換」ではありません。タスクリスト、脚注、深いネスト、絵文字ショートコードなどは、たぶん期待通りには動きません。期待通りに動いたら、それは偶然です。

### English

The world has plenty of fine Markdown parsers — marked.js, markdown-it, and others. This tool uses none of them. The parser is written by hand, inline, in the same HTML file.

The reason is simple: zero external dependencies. One self-contained HTML file that works whether the CDN is down, the network is gone, or the year is 2099 — as long as the file still exists.

That said, a hand-rolled parser will not be a perfect clone of GitHub Flavored Markdown. The goal was "readable for most things, most of the time," not "fully compliant." Task lists, footnotes, deeply nested constructs, and emoji shortcodes may not behave as expected. If they do, count it as a happy accident.

---

## 使い方 / How to use

### 日本語

1. `markdown_viewer.html` をブラウザで開く
2. 左のドロップエリアに `.md` ファイルを放りこむか、エリアをクリックしてファイルを選ぶ
3. 読む
4. 必要に応じて、右上のボタンでダークモードに切り替えたり、上部のスライダで読みやすい幅に調整したりする
5. 原文も見たくなったら「Show Source」を押す。ついでに編集もできます

たぶん、これで使い方の説明は終わりです。

### English

1. Open `markdown_viewer.html` in your browser
2. Drop a `.md` file onto the left panel, or click it to choose one
3. Read
4. Optionally, toggle dark mode, slide the reader width, or peek at the raw source
5. Click "Show Source" if you want to view or lightly edit the raw Markdown

That is most of it.

---

## やらないこと / What it does NOT do

### 日本語

本ツールは Markdown を読むためのものです。下記のことは、やりません。

- 本格的な Markdown エディタとして使うこと（Show Source で多少いじれますが、IDE ではありません）
- 複数の Markdown ファイルを横断検索すること
- 文書の保存、公開、配布、バージョン管理
- AI による要約、翻訳、重要箇所のハイライト
- クラウド同期、リアルタイム共同編集、コメント機能
- 世界征服

「軽量」というのは、「軽い」というよりも、「軽い分だけのことしかしない」という意味でもあります。

### English

This tool reads Markdown. It does not:

- Function as a full Markdown editor (Show Source allows light edits, but it is not an IDE)
- Search across multiple Markdown files
- Save, publish, distribute, or version-control documents
- Summarize, translate, or highlight content using AI
- Sync to the cloud, support real-time collaboration, or handle comments
- Take over the world

"Lightweight" here means both "small" and "does small things, on purpose."

---

## プライバシー / Privacy

### 日本語

読み込んだファイルは、ブラウザのなかで完結して処理されます。どこにも送信されません。送信先がないので、送信のしようがない、とも言えます。これは、もっとも信頼できる種類のプライバシー保護です。

### English

Loaded files are processed entirely in your browser. Nothing is uploaded. There is also nowhere to upload it to, which is arguably the most reliable form of privacy.

---

## 対応している Markdown 記法 / Supported Markdown

### 日本語

- 見出し（`#` から `######`、自動で id が振られます）
- 段落
- 強調（`**bold**`、`*italic*`、`__bold__`、`_italic_`、`~~strikethrough~~`）
- インラインコード
- コードブロック（```` ``` ```` または `~~~` で囲む。言語名も保持します）
- 引用（`>`、ネスト可）
- リスト（順序あり、順序なし）
- 表（`|` 区切り、`:---:` による整列指定にも対応）
- 水平線（`---`、`***`、`___`）
- リンク、画像、自動リンク（URL は安全な scheme のみ許可されます）
- フロントマター（`---` で囲んだ YAML 風ブロック）

### English

- Headings (`#` through `######`, with auto-generated slug IDs)
- Paragraphs
- Emphasis (`**bold**`, `*italic*`, `__bold__`, `_italic_`, `~~strikethrough~~`)
- Inline code
- Fenced code blocks (```` ``` ```` or `~~~`, with language tag preserved)
- Blockquotes (`>`, nestable)
- Ordered and unordered lists
- Tables with alignment (`:---:`)
- Horizontal rules (`---`, `***`, `___`)
- Links, images, autolinks (URLs are sanitized to safe schemes)
- Front matter (YAML-style block)

---

## ファイル構成 / File structure

```text
.
├── markdown_viewer.html   # 本体。すべてはこのなかに入っている / Everything lives here
├── README.md              # この文書 / This document
└── LICENSE                # MIT License
```

---

## ライセンス / License

MIT License です。自由に使い、改造し、配布してください。
The MIT License. Use it, modify it, share it.

---

## おわりに / Closing note

### 日本語

Markdown は、書く人にとっては書きやすく、読む人にとっては意外と読みにくいフォーマットだと思います。本ツールが解決しようとしているのは、その後半部分だけです。

良い文書を読むときには、せめて姿勢くらいは整えたいものです。たぶん、それくらいの気持ちで作りました。

### English

Markdown is easy to write but, in raw form, surprisingly hard to read. This tool tries to fix the second half of that sentence, and only that half.

If you are going to read something, you might as well sit up straight. That is roughly the spirit behind this tool.

---

## 作成者 / Author

しばやま

©︎ 2026 しばやま
