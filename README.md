---
project: Markdown Viewer
version: v2.0「青の時代」/ the blue period
author: しばやま
dependencies: ゼロ。念のため二度数えました / none, counted twice
ships as: 一枚の .html ファイル / a single .html
best enjoyed with: 椅子と珈琲と、すこしの静けさ / a chair, coffee, a little quiet
leaves your browser: 何も。送る先がそもそもありません / nothing; there's nowhere to send it
---

# Markdown Viewer

![Markdown Viewer v2.0](https://img.shields.io/badge/Markdown%20Viewer-v2.0-0969da?style=flat-square) ![dependencies 0](https://img.shields.io/badge/dependencies-0-2ea043?style=flat-square) ![ships as 1 HTML file](https://img.shields.io/badge/ships%20as-1%20HTML%20file-0969da?style=flat-square) ![offline first](https://img.shields.io/badge/offline-first-2ea043?style=flat-square) ![telemetry none](https://img.shields.io/badge/telemetry-none-2ea043?style=flat-square) ![license MIT](https://img.shields.io/badge/license-MIT-2ea043?style=flat-square) ![vibes immaculate](https://img.shields.io/badge/vibes-immaculate-8957e5?style=flat-square)

*※ ちなみに、このプロジェクトで外と通信するのは、このバッジだけです。アプリ本体は、相変わらず何もしゃべりません。このバッジの行儀の悪さは、いま直しているところです。*
*By the way, these badges are the one part of this project that talks to the outside world. The app itself stays silent. The badges' attitude is, for now, under correction.*

> Markdown を、ちゃんと読みたい。そのための一枚の HTML です。手もとで、静かに、すこしだけ美しく。
> Markdown, treated as something worth reading. One HTML file, quietly, with a little grace.

`single-file` · `zero-dependencies` · `offline-first` · `privacy-by-design` · `hand-rolled-parser` · `MIT` · `v2.0`

いま、この文章を読んでいるその画面は、たぶん、この文章が説明しているツールそのものです。説明する側とされる側が、同じ場所でぴったり重なっている。読んでいて少し不思議な気分になったら、それで正解。その気分こそが、このツールの正体です。

You are, most likely, reading this very sentence inside the very tool it describes. The teller and the told, gently overlapping on one screen. If a small vertigo just climbed your spine, good. That vertigo is the whole product.

> [!NOTE]
> この文書は、説明書でありながら、その説明書のデモにもなっています。下に出てくるアラートも、表も、チェックボックスも、色つきのコードも、ぜんぶ「説明するふりをして、その機能を実際に見せる」ために並べてあります。地図の中に、その地図そのものが小さく描き込まれている。ちょうどそんなふうに、この README も、自分を映しているツールの実力を、README 自身が実演してみせています。
> This file is a manual and, at the same time, a demo of that manual. Every alert, table, checkbox, and tinted snippet below is here to show off the very feature it pretends to merely explain. Like a map that contains a smaller copy of itself, this README is drawing the hand that draws it.

---

## 目次 / Table of contents

- [なぜ存在するのか / Why this exists](#なぜ存在するのか--why-this-exists)
- [創世記 / Genesis](#創世記--genesis)
- [クイックスタート / Quick start](#クイックスタート--quick-start)
- [機能 / Features](#機能--features)
- [構文の総合ショーケース / The grand syntax showcase](#構文の総合ショーケース--the-grand-syntax-showcase)
- [不思議の環 / Strange loops](#不思議の環--strange-loops)
- [操作 / Controls](#操作--controls)
- [プライバシー / Privacy](#プライバシー--privacy)
- [やらないこと / What it will not do](#やらないこと--what-it-will-not-do)
- [自前パーサ / The hand-rolled parser](#自前パーサ--the-hand-rolled-parser)
- [用語集 / Glossary](#用語集--glossary)
- [トラブルシューティング / Troubleshooting](#トラブルシューティング--troubleshooting)
- [FAQ / よくある質問](#faq--よくある質問)
- [ベンチマーク / Benchmarks](#ベンチマーク--benchmarks)
- [ロードマップ / Roadmap](#ロードマップ--roadmap)
- [変更履歴 / Changelog](#変更履歴--changelog)
- [ブラウザ対応 / Browser support](#ブラウザ対応--browser-support)
- [ファイル構成 / File structure](#ファイル構成--file-structure)
- [クレジット / Credits](#クレジット--credits)
- [ライセンス / License](#ライセンス--license)
- [おわりに / Closing note](#おわりに--closing-note)

> この目次には、目次そのものを指す項目だけが、そっと抜いてあります。すべての節をならべる目次は、自分のことまでならべるべきなのか。その問いには、近づかないでおきます。
> One entry is quietly missing from this table of contents: the one that would point to the table of contents itself. Should a list of all sections also list itself? We'll keep our distance from that question.

> 上のリンクは、ちゃんと動きます。見出しにふれると、小さなアンカーがそっと現れて、その一文へのパーマリンクになります。
> The links above really work. Brush a heading and a small anchor appears, like a quiet butler offering a permalink.

---

## なぜ存在するのか / Why this exists

Markdown は、書くぶんには気持ちのいいものです。やっかいになるのは、書き終えて、さあ読もう、というときから。

テキストエディタで `.md` を開くと、`#` や `**`、`>`、`|` といった記号が、本文のあいだに散らばっています。書くときには頼りになる記号も、ただ静かに読みたいだけのときには、すこし目ざわりです。どこかへ push すればきれいに表示されるとはいえ、読みたいだけで毎回 push するのは、サンドイッチをひとつ取るのにフォークリフトを呼ぶようなもので、いささか大げさです。

そこで、フォークリフトのいらないサンドイッチを用意しました。`.md` を一枚、放り込むだけ。すぐに、静かで読みやすい文書に変わります。処理はぜんぶブラウザの中で完結して、どこにも送られません。奥ゆかしいからではなく、そもそも送る先がないからです。この話には、あとでまた、すこし得意げに戻ってきます。

Markdown is a pleasure to write. The trouble starts the moment you stop writing and want to read.

Open a `.md` in a text editor and you meet a thicket of `#`, `**`, `>`, and `|` threaded through your prose. Lovely for editing, a little in the way of simply reading. You could push it somewhere to render it nicely, but pushing a file just to read it is like calling a forklift to lift one sandwich.

So here is a sandwich that needs no forklift. Drop in a single `.md`, and it becomes a clean, quiet document right away. Everything happens inside your browser, and nothing is sent anywhere. Not out of modesty, but because there's nowhere to send it. We'll come back to that, a little smugly, more than once.

> 書くのは楽しい。読むのは、たいてい、その後片づけです。このツールがするのは、その後片づけを、ほんの少しだけ美しくすること。それだけです。
> Writing is fun. Reading is usually the cleanup afterward. This tool just makes that cleanup a little prettier, and nothing more.

---

## 創世記 / Genesis

はじめに、テキストがありました。`#` も `>` も `|` も、まだただの記号で、意味になる手前で、じっと待っていました。`.md` の上には、まだ形のないものが広がっていた。

そこへ、ファイルを一枚、放り込む。ツールは、小さな声で「光あれ」と言います。すると見出しが立ち上がり、段落が肩のちからを抜き、表が自分で縞を引きはじめる。混沌は、一拍おいて、文書になります。

無から作るのは、たいてい難しいものです。けれどこのツールは、ほんとうに無から始めます。依存はゼロ。借りてきた土も、外から運んだ石も、ひとつもありません。あるのは、一枚の HTML と、あなたの `.md` が一枚。それだけで足ります。

それから、名づけがありました。創世記でも、最初の仕事のひとつは名づけだったはずです。ここでも同じで、見出しはひとつずつ名前（`id`）を授かります。名づけられて、はじめてリンクの宛先になる。名前のないものには、たどり着けません。聖書というより、ただの仕様の話ですが。

In the beginning, there was text. The `#`, the `>`, the `|` were still mere marks, waiting just short of meaning. The face of the `.md` was formless and void.

Then you drop in a file, and the tool says, quietly, let there be light. Headings rise, paragraphs unclench their shoulders, tables begin to stripe themselves. After a beat, the chaos becomes a document.

Making something from nothing is usually hard. This tool, though, really does start from nothing. Zero dependencies: no borrowed soil, no stone hauled in from outside. There is one HTML file and your one `.md`, and that is enough.

And then there was naming. In Genesis, one of the first tasks was to name things. Here it's the same: each heading is granted a name (an `id`), and only once named does it become a place a link can reach. What has no name cannot be found. Less scripture than specification, but still.

> 七日はかかりませんでした。だいたい、一拍です。
> It did not take seven days. About one beat, give or take.

---

## クイックスタート / Quick start

導入の手順を、一字もはぶかずに書いておきます。
The complete installation guide, with nothing left out:

```bash
# 全1ステップ。 / Step 1 of 1.
open markdown_viewer.html
# これで設定は完了です。 / That completes setup.
```

そのあとは、

1. 左の枠に `.md` を一枚ほうりこむ。または、クリックして選ぶ。
2. 読む。
3. 気が向いたら、**Dark Mode** を切り替え、**Reader width** をずらし、**Show Source** をのぞく。
4. 4番目はありません。これで全部です。どうぞ、よい読書を。

Then:

1. Toss a `.md` onto the left panel, or click to choose one.
2. Read.
3. If you feel like it, toggle **Dark Mode**, nudge **Reader width**, peek at **Show Source**.
4. There's no step four. That's everything. Enjoy the read.

> [!TIP]
> コードブロックにふれると、右上から **Copy** ボタンがすっと出てきます。押すと、ほんの一瞬だけ、得意げな緑の「Copied!」に変わります。このアプリが見せる、ほぼ唯一のお祝いです。
> Brush a code block and a **Copy** button slides out at the top-right. Press it and, for a moment, it turns into a smug little green "Copied!", which is about the only celebration this app allows itself.

---

## 機能 / Features

| 機能 / Feature | 対応 / Status | ひとこと / Notes |
| --- | :---: | --- |
| 自己完結した単一 HTML / Single self-contained HTML | ✅ | ビルドもサーバも CDN もなし / No build, server, or CDN |
| 外部依存 / External dependencies | ❌ | なくて困っているのではなく、わざとです / Not a lack, but a choice |
| ほうるかクリックで開く / Drag-drop or click | ✅ | 好みは人それぞれなので両方 / Both, since tastes differ |
| 明暗ふたつのテーマ / Light and dark | ✅ | 選択を覚え、初回は OS にたずねます / Remembers you; asks the OS first |
| シンタックスハイライト / Syntax highlighting | ✅ | JS/TS・Python・shell・CSS・JSON、ぜんぶ自前 / hand-rolled |
| GitHub 風アラート / Alerts | ✅ | `NOTE` `TIP` `IMPORTANT` `WARNING` `CAUTION` |
| タスクリスト / Task lists | ✅ | `- [ ]` と `- [x]` が本物のチェックボックスに |
| 桁揃えと縞模様の表 / Tables | ✅ | いま見ている、この表のこと / the very one you're reading |
| 見出しアンカー / Heading anchors | ✅ | ふれるとパーマリンクが出ます / hover for a permalink |
| 読了時間の見積もり / Reading time | ✅ | 二言語ぶんの計算（後述）/ bilingual arithmetic, see below |
| フロントマターの表示 / Front matter panel | ✅ | 冒頭のあの箱は YAML 生まれ / that box up top |
| 印刷レイアウト / Print layout | ✅ | 飾りを脱いで、言葉だけ残します / sheds the chrome, keeps the words |
| テレメトリ / Telemetry | ❌ | 誰が読んでいるのかも、知りません。どうも / Hi, though |

---

## 構文の総合ショーケース / The grand syntax showcase

ここから先で、この文書は遠慮をやめます。下にならぶものは、説明であると同時に、すべてが「生きた見本」です。
From here, the document drops its modesty. Everything below is a living exhibit.

### 見出しと、その相棒のアンカー / Headings and the anchors that love them

これは `h3` です。もっと下には `h4` もひそんでいます。見出しはどれも、こっそり `id` を持っていて、ふれるとアンカーがそっと顔を出します。おかげで、「ここを読んでほしい」という一文に、ぴたりとリンクを張れます。
This is an `h3`. Further down, `h4`s are hiding. Each heading quietly carries an `id` and, when brushed, sprouts an anchor, so you can link to the exact sentence you mean.

#### つつましい h4 / A humble h4

あります。小さいです。せいいっぱいやっています。
It exists. It is small. It is doing its best.

### 強調まわりの、ちょっとした見せ場 / Emphasis and small theatrics

**太字**、*斜体*、_これも斜体_、__これも太字__、それから ~~とっくに撤回した思いつき~~ が使えます。インラインの `コード` は `こんなふう` に出て、リンクは [こんなふう](https://example.com "ごくふつうのリンク") になります。素の URL もそのままリンクになるので、https://daringfireball.net/projects/markdown/ も、わざわざ何もしなくてもそのまま押せます（そのリンクの先が、2004 年に Markdown が生まれた場所です）。

You get **bold**, *italic*, _also italic_, __also bold__, and ~~notions we've since dropped~~. Inline `code` shows up `like so`, and links dress themselves [like this](https://example.com "a perfectly ordinary link"). Bare URLs become links on their own, so https://daringfireball.net/projects/markdown/ is clickable without lifting a finger (that link leads to where Markdown was born, in 2004).

### リスト、整ったものと、そうでないもの / Lists, ordered and otherwise

順番に並んでいると安心する人のための、順序つきリスト。
An ordered list, for people who like to be told what to do:

1. ファイルを開く。 / Open the file.
2. 文字を読む。 / Read the words.
3. 静けさが体にしみこむのを待つ。 / Wait for the quiet to sink in.
4. 誰かに教える。教えなくてもいい。強制も解析も、ここにはありません。 / Tell someone, or don't. No pressure, no analytics.

それ以外のみんなのための、順序なしリスト。
An unordered list, for everyone else:

- Serif はそっと引退して、すっきりしたシステムフォントが越してきました。 / Serif retired; clean system fonts moved in.
- 青と白も、いっしょにやってきました。 / Blue and white came along too.
- 珈琲だけは、変わらずそこにあります。 / The coffee, as ever, stays.

### タスクリスト / Task lists

本物の（行儀よく無効化された）チェックボックスで描く、本物のチェックリスト。
A real checklist, with real (politely disabled) checkboxes:

- [x] Markdown を表示する / Render Markdown
- [x] その姿を美しく保つ / Look good doing it
- [x] 見返りをいっさい求めない / Ask for nothing in return
- [ ] 洗濯物をたたむ / Learn to fold laundry
- [ ] 自我に目覚める（v3.0 に持ち越し）/ Achieve sentience (deferred to v3.0)

### 表、意見つき / Tables, with opinions

表は左・中央・右の揃え方を読み取り、目で追いやすいように、自分で縞模様を引きます。
Tables understand left, center, and right alignment, and stripe themselves so the eye won't wander:

| 道具 / Tool | 依存 / Deps | 外に出る？ / Leaves you? | だいたいの雰囲気 / Vibe |
| :--- | :---: | :---: | ---: |
| **この器 / This viewer** | なし / none | 出ない / never | 静かな書庫 / a quiet library |
| 画面上の編集ツール / Online editors | 多い / many | たいてい / usually | にぎやかな喫茶店 / a busy café |
| 拡張機能 / Extensions | そこそこ / some | ときどき / sometimes | 親切な他人 / a helpful stranger |
| IDE のプレビュー / Your IDE | IDE まるごと / a whole IDE | 出ない / no | 作業台 / a workbench |

### コード、ちゃんと色つきで / Code, with actual colors

このプロジェクトが依存しているパッケージを、JavaScript で全部ならべてみます。
The project's complete dependency tree, drawn in JavaScript:

```js
// このプロジェクトが頼っている、外部パッケージの全リスト。
// The full list of third-party packages this project relies on.
const dependencies = [];

console.log(`Dependencies: ${dependencies.length}`); // => Dependencies: 0
// この空っぽの配列を、ひそかに誇っています。
// We are quietly proud of this empty array.
```

短い文章に「0 分」とは言わない、読了時間の計算（Python）。
The reading-time estimator, in Python, refusing to tell a short note "0 min":

```python
import math

def reading_minutes(chars: int, words: int) -> int:
    # 日本語はだいたい 650 字/分、英語は 220 語/分。長いほうを採用。
    # Japanese ~650 chars/min; English ~220 words/min. Take the longer.
    by_chars = math.ceil(chars / 650)
    by_words = math.ceil(words / 220)
    return max(1, by_chars, by_words)  # 「0 min」とは絶対に言わない / never say "0 min"

print(reading_minutes(chars=3200, words=480))
```

全体を落ち着いた色にまとめる、テーマの定義（CSS）。
The theme, in CSS, keeping everything calm:

```css
:root {
  --accent: #0969da;      /* 落ち着いた、よく眠った青 / a calm, well-rested blue */
  --bg: #f7faff;          /* 白、でも角の立たない白 / white, but a gentle white */
  --vibe: "reading, not editing";
}
```

そして設定ファイル（JSON）。見どころは「何がないか」です。
And the configuration file, in JSON. Its charm is in what's absent:

```json
{
  "config": null,
  "settings": "ありません。それが機能です / there are none, and that is the feature",
  "telemetry": false,
  "accounts": false,
  "cloud": "ぜったいにない / absolutely not",
  "whatYouDo": "ファイルを開いて、ファイルを読む / open file, read file"
}
```

知らない言語が来たら、ハイライタはそっと身を引きます。色はつけず、ただ安全に逃がすだけ。
For a language it doesn't know, the highlighter bows out gracefully. No colors, just safe escaping:

```rust
fn main() {
    // ハイライタ「この言語は存じません」/ highlighter: "I don't know this one."
    println!("でも <script> は今も安全に逃がされます / but <script> is still escaped safely");
}
```

### アラート、5つの顔 / Alerts, all five flavors

GitHub 風のアラート記法（`> [!NOTE]` とその仲間）に、アイコンつきで対応しています。
GitHub-style alert syntax (`> [!NOTE]` and friends) is fully supported, icons and all:

> [!NOTE]
> Note は、ただの事実で、ほどほどに役立つこと向け。たとえば「これはオフラインで動く」とか。
> Notes are for things that are simply true and mildly useful, like "this works offline."

> [!TIP]
> Tip は、小さな喜び向け。たとえば **Reader width** のスライダーは、ちょうどいい行の長さなんて人によってばらばらだから、という、ただそれだけの理由で付いています。それでいいんです。
> Tips are for small joys. The **Reader width** slider, for instance, exists only because nobody agrees on a comfortable line length. And that's fine.

> [!IMPORTANT]
> フロントマター（冒頭の YAML の箱）は、ファイルのいちばん最初の行にあるときだけ認識されます。それ以外の場所に置くと、ただの本文として、何も言わずにすねます。
> Front matter (the YAML box up top) is only recognized when it sits on the very first line. Put it anywhere else and it sulks, silently, as plain text.

> [!WARNING]
> この Markdown パーサは手書きで、めざすのは「だいたい、たいてい、ちゃんと読める」であって、「仕様に完全準拠」ではありません。深く入れ子になった構造は、ときどき自分の意見を持ちはじめます。
> The parser is hand-written and aims for "readable for most things, most of the time," not "fully spec-compliant." Deeply nested structures sometimes develop opinions of their own.

> [!CAUTION]
> 読み込んだデータは、本当にどこにも行きません。人によっては、これが思いのほか、じんと来るようです。どうぞ安心して、先へ進んでください。
> Your data really goes nowhere. For some people this turns out to be unexpectedly moving. Please proceed with a healthy sense of relief.

### 引用、入れ子も含めて / Blockquotes, including the nested kind

> 文書は、蛍光灯の下で読み解くものではなく、くつろいで味わうものです。
> A document isn't meant to be decoded under fluorescent light, but read in comfort.

引用は入れ子にもできます。発言を別の誰かのものに取り違える、あの由緒正しい手口です。
And blockquotes can nest, which is the time-honored way to misattribute a sentence:

> 私は、人が私の言葉として引いたことの、半分も言っていない。
> I never said half the things people quoted me as saying.
>> 誰かを引く誰かを、さらに引く、誰か / someone, quoting someone, quoting someone

---

## 不思議の環 / Strange loops

ひとつの文が自分を指さすと、おかしなことが起きます。「この文は表示されている」と書けば、その文は、表示されるというだけで、自分の言っていることを証明してしまう。主張と証拠が、同じ一行の上で、ぴたりと重なるわけです。

このビューアが自分の README を映すときも、同じことが起きています。道具が、自分の取扱説明書を、自分の手で組み上げている。`render(README)` を計算しても、出てくるのは README そのもの。押しても動かない、関数の不動点のような場所です。自分のソースをそのまま吐き出すプログラム（クワインと呼びます）の、意味だけをなぞった親戚、と言ってもいい。ホフスタッターなら、これを「不思議の環」と呼んだはずです。エッシャーの二本の手が、たがいを描き合うように。バッハの旋律が、いつのまにか自分の尻尾をくわえているように。

When a sentence points at itself, something strange happens. Write "this sentence is being displayed," and the sentence proves its own claim just by being displayed. The proof and the thing proven shake hands on a single line.

The same thing happens when this viewer renders its own README. A tool, typesetting the manual for that very tool, with its own hands. Compute `render(README)` and out comes the README itself: a fixed point, the place that won't move when pushed, a loose cousin of the quine that prints its own source. Hofstadter would have called it a strange loop: Escher's two hands drawing each other, a theme of Bach's that has somehow bitten its own tail.

### 亀とアキレスの、短い対話 / A short dialogue between the Tortoise and Achilles

**アキレス：** いま僕が読んでいるこの文章は、この文章を映している、当のツールの説明書なんだね。

**亀：** そのとおり。そして、君がいま読み終えたその一文も、その説明書の一部だ。

**アキレス：** ……ということは、まさにこの一文も？

**亀：** もちろん。ようこそ、ループへ。出口は、君が入ってきた、その同じ扉だよ。

**Achilles:** The text I'm reading is the manual for the very tool that displays the text.

**Tortoise:** Just so. And the sentence you just finished is itself part of that manual.

**Achilles:** ...which means this very sentence, too?

**Tortoise:** Naturally. Welcome to the loop. The exit is the same door you came in by.

それから、自分のことを語る箇条書きを、ここに置きます。こういう自分で自分を数える文を、ガードナーは好んで集めていました。
And here, a list that talks about itself. Gardner liked to collect sentences that count themselves like this.

- この箇条書きには、ちょうど3つの項目があります。 / This list has exactly three items.
- そのうちのひとつが、いま読んでいる、これです。 / One of them is this one, the one you're reading.
- そして3つめが、これ。これで、勘定はぴったり合いました。 / And the third is this. The count now balances.

> [!NOTE]
> ゲーデルにならって白状すると、この README は、自分がちゃんと完全かどうかを、自分の中だけでは証明できません。もし何か足りないとしたら、それを書くはずの項目こそが、ちょうど、ここから抜け落ちています。
> A confession, after Gödel: this README can't prove its own completeness from within itself. If something is missing, the very entry that would record it is, precisely, what's missing.

---

## 操作 / Controls

ツールバーにできることを、ぜんぶ表にまとめました。
Everything the toolbar can do, in one tidy table:

| 操作 / Control | 何が起きるか / What it does |
| --- | --- |
| **Open Markdown** | ディスクからローカルの `.md` を選ぶ / Pick a local `.md` from disk |
| **ドラッグ＆ドロップ / Drag-and-drop** | 左の枠に投げると受け止めます / Throw a file at the left panel; it catches |
| **Dark / Light Mode** | 明暗を切り替え、選択を覚えます / Toggle the theme; your choice is kept |
| **Show / Hide Source** | 原文を出して、その場で書き換える（約 180ms で再描画）/ Reveal the source and edit it live |
| **Reader width** | 本文の幅を 680px から 1040px で調整 / Tune the column from 680px to 1040px |
| **Print** | 飾りを隠して、紙の形にする / Hide the chrome; make a paper shape |
| **Clear** | 画面を白紙に戻して、やり直す / Empty the canvas; start over |

---

## プライバシー / Privacy

読み込んだファイルは、ぜんぶブラウザの中だけで処理されます。外へは、何も送りません。

多くのツールが同じことを約束しながら、その裏でこっそりフォントを取りに行ったり、CDN をたたいたり、「匿名の利用統計」という名目で、外へそっとデータを送り返したりします（「匿名の」は、ソフトウェア業界でいちばん約束ばかりが先走る形容詞です）。このツールは、外部リソースをひとつも見に行きません。うっかり通信し忘れる心配もありません。そもそも、する通信がないからです。結局、いちばん安全なのは、最初から誰にも渡していないデータです。

Every loaded file is processed only inside your browser. Nothing at all is sent outside.

Plenty of tools make the same promise, then quietly slip off to fetch a font, ping a CDN, or phone home under the name "anonymous usage statistics" (the most over-promised adjective in software). This tool references no external resource at all. There's no call to forget to make. The most trustworthy safety is that of data that was never handed to anyone in the first place.

> [!CAUTION]
> 完全なプライバシーには、ちょっとした副作用もあります。うまくいかないとき、原因を教えてくれるサーバのログもなく、にらむダッシュボードもなく、文句を言う相手すらいません。いるのは、自分と、ファイルと、ブラウザだけ。その日の気分しだいで、これは気楽にも、心細くも感じられます。
> A side effect of total privacy: when something breaks, there's no server log to blame, no dashboard to glare at, not even anyone to email. There's just you, a file, and a browser. Depending on your week, that's either freeing or frightening.

---

## やらないこと / What it will not do

機能の一覧は、できないことまで並べて、はじめて誠実になります。
A feature list is only honest once it includes the empty seats:

- [ ] 本格的な IDE のように Markdown を編集する（Show Source で軽く直せますが、それ以上は無理）/ Edit like a full IDE
- [ ] 複数のファイルを横断で検索する / Search across many files
- [ ] 文書を保存・公開・同期・バージョン管理する / Save, publish, sync, version
- [ ] AI で要約したり翻訳したりする / Summarize or translate with AI
- [ ] Mermaid の図や KaTeX の数式を描く / Render Mermaid or KaTeX
- [ ] 脚注、絵文字ショートコード、深い入れ子に対応する / Footnotes, emoji shortcodes, deep nesting
- [ ] 浮かぶアイコンつきでリアルタイム共同編集する / Real-time collaboration with floating avatars
- [ ] 世界を征服する / Take over the world

ここでいう「軽量」は、「小さい」と「あえて、やることを少なくしてある」の両方の意味です。少しのことをやって、そこで、すっと止まる。世の中のソフトウェアの多くより、ずっと節度があります。
"Lightweight" here means both "small" and "deliberately does little." It does a few things, then stops cleanly. Rather more restraint than most software manages.

---

## 自前パーサ / The hand-rolled parser

世の中には優秀な Markdown パーサがいくつもあります。`marked`、`markdown-it`、ほかにもいろいろ。このプロジェクトは、そのどれも使いません。パーサは、ほかのすべてと同じ一枚の HTML の中に、手書きで書いてあります。

理由は単純です。「依存ゼロ」は、文字どおりの *ゼロ* でなければならなかった。CDN が落ちていても、ネットが消えていても、西暦 2099 年でも、ファイルさえあれば動く、一枚で完結した HTML。

シンタックスハイライタも同じです。本物の言語文法ではなく、小さな手製のトークナイザにすぎません。コメント、文字列、予約語、関数名を色づけるくらいの知恵はあって、そして「知らないものには黙って手を出さない（安全に逃がす）」という分別もあります。知らない言語に出会うのは、ちいさなバベルのようなものですが、慌てず、色をあきらめて、文字をそのまま無事に通すだけです。

There are plenty of fine Markdown parsers out there: `marked`, `markdown-it`, and others. This project uses none of them. The parser is written by hand, inside the same single HTML as everything else.

The reason is simple. "Zero dependencies" had to mean a literal *zero*. One self-contained HTML that runs whether the CDN is down, the network is gone, or the year is 2099, as long as the file still exists.

The highlighter is the same: not a real grammar, just a small homemade tokenizer. It knows enough to color a comment, a string, a keyword, a function name, and it knows to keep quiet about whatever it doesn't recognize (escaping it, safely). Meeting a language it doesn't know is a small Babel, but it doesn't panic: it gives up on color and passes the characters through, intact.

```js
// ハイライタが考えていること、その名誉のために要約すると。/ How the highlighter thinks, abridged for its dignity:
function tokenType(word, lang) {
  if (KEYWORDS[lang].has(word)) return "keyword";
  if (LITERALS[lang].has(word)) return "literal";
  if (nextNonSpaceChar === "(") return "fn";
  return "plain"; // 迷ったら、堂々と、何もしない / when in doubt, do nothing loudly
}
```

GitHub Flavored Markdown の完全なクローンか。いいえ。もし何か風変わりなものが、たまたま正しく表示されたら、それは幸運な偶然ということにして、誰にも言わないでおきましょう。
Is it a perfect clone of GitHub Flavored Markdown? It is not. If something esoteric happens to render correctly, treat it as a happy accident, and tell no one.

---

## 用語集 / Glossary

このプロジェクトをわかるために必要な、ごく少しの言葉。
The handful of words you need to make sense of this project:

**Markdown**：書くには天国、生のまま読むには煉獄、という書式。このツールが引き受けるのは、煉獄のほうです。
A format that's heaven to write and purgatory to read raw. This tool takes on the purgatory.

**依存 / Dependency**：いつか裏切るために、誰かがあらかじめ書いておいたコード。このプロジェクトの保有数は、ゼロ。
Code someone wrote in advance, the better to betray you later. Count in this project: zero.

**オフライン / Offline**：むかしは初期設定だったもの。いまは贅沢品として売り直されています。このツールでは、また初期設定に戻りました。
What used to be the default, since rebranded as a luxury. Here, it's the default again.

**不思議の環 / Strange loop**：階層を昇りきったはずが、いつのまにか出発点に立っている、あの感覚。このツールが自分の README を映すとき、ちょうどそこにいます。
That feeling of having climbed a hierarchy only to end up, somehow, back at the start. When this tool renders its own README, that's exactly where you are.

**不動点 / Fixed point**：動かそうとしても、そこだけ動かない点。`render(README)` がまた README になる、まさにあの状態のことです。
A point that won't move no matter how you push it. Exactly the state where `render(README)` comes back as the README.

**クワイン / Quine**：自分自身のソースコードを、そっくり出力するプログラム。このツールは厳密にはそうではありませんが、意味のうえで、よく似た尻尾をくわえています。
A program that prints its own source verbatim. This tool isn't strictly one, but in meaning it bites a very similar tail.

**バベル / Babel**：言葉が乱れて、たがいに通じなくなった、あの塔の話。このページは逆に、二つの言葉を、わざと仲良くならべています。
The tower where language was confounded. This page does the opposite, setting two languages side by side on purpose.

**自己言及 / Self-reference**：この定義のことです。
This definition.

---

## トラブルシューティング / Troubleshooting

**Q. 真っ白で、何も出ません。** まず、ファイルは開きましたか。次に、Markdown ファイルを読み込みましたか。だいたいこの2つです。
**Q. It's blank.** First: did you open the file? Then: did you load a Markdown file into it? It's almost always one of those two.

**Q. データはどこに送られましたか。** どこにも。本当に。これは仕様であって、不具合ではありません。
**Q. Where was my data sent?** Nowhere. Truly. That's a feature, not a defect.

**Q. ダークモードが眩しすぎます。** それはライトモードです。右上のボタンを押してください。
**Q. Dark mode is too bright.** That's light mode. Please press the button at the top-right.

**Q. コードに色がつきません。** たぶん、ハイライタがその言語を知らないのです。本文は無事。中身も無事。ただ、ハイライタのプライドだけが、すこし傷ついています。
**Q. My code isn't colored.** The highlighter probably doesn't know that language. Your text is fine, your content is fine; only its pride is slightly not fine.

**Q. サポートに連絡したいです。** サポートは、あなたです。こんにちは。よくやっています。
**Q. I'd like to contact support.** You are support. Hello. You're doing great.

---

## FAQ / よくある質問

**インストーラはありますか？ / Is there an installer?**
動詞ならあります。「開く」。それがインストーラです。 / There's a verb: "open." That is the installer.

**npm パッケージ / Docker イメージ / Kubernetes オペレータは？ / Where's the npm package / Docker image / Kubernetes operator?**
落ち着いて、深呼吸を。HTML が一枚あるだけです。自分宛にメールで送れます。 / Breathe. It's one HTML file. You can email it to yourself.

**飛行機の中、地下のシェルター、ネットに一度も触れたことのないノート PC でも動きますか？ / Offline, on a plane, in a bunker, on a laptop that's never met the internet?**
はい、はい、はい、そしてとくに、はい。 / Yes, yes, yes, and especially yes.

**追跡されていますか？ / Does it track me?**
ページを読み込み直すたびに、誰が来ていたか、きれいに忘れます。 / It can't even remember you exist between reloads.

**読了時間は「3 分」だったのに、11 分かかりました。 / It said 3 minutes; it took me 11.**
あの数字は、あくまで目安です。拘束力のある契約ではないので、どうぞお好きな速さで。 / The estimate is a polite suggestion, not a binding contract. Read at the speed of joy.

**なぜ青なのですか？ / Why blue?**
青は静かで、読みやすくて、言葉のじゃまをしません。それに、白によく映える。v2.0 は、なんといっても「青の時代」です。 / Blue is calm, legible, and steps back from in front of the words. It also looks good on white. v2.0 is, above all, "the blue period."

**色やフォントは変えられますか？ / Can I change the colors and fonts?**
冒頭に読みやすい CSS 変数がならんだ、一枚の HTML です。開いて、好きにいじってください。もう、あなたのものです。 / It's a single HTML file with readable CSS variables at the top. Open it, tinker. It's yours now.

---

## ベンチマーク / Benchmarks

どこまでも非科学的で、計測の単位は「気分」です。
Rigorously unscientific; the unit of measurement is vibes.

| 指標 / Metric | この器 / This viewer | 世間の平均 / Industry average |
| :--- | :---: | :---: |
| 最初の段落が出るまで / Time to first paragraph | ほぼ一瞬 / instant-ish | 「読み込み中…」/ "loading…" |
| 起動時の通信回数 / Network requests on load | 0 | はい / yes |
| 必要なアカウント数 / Accounts required | 0 | 最低ひとつ / at least one |
| Cookie の同意バナー / Cookie banners | 0 | ちょっとした博物館 / a small museum |
| 端末を出ていったファイル / Files that left your machine | 0 | 聞かないのが吉 / best not to ask |
| 1 セッションあたりの心の平和 / Existential calm per session | 高 / high | まちまち / variable |

---

## ロードマップ / Roadmap

野心的で、拘束力はなく、たぶんこのまま。
Ambitious, non-binding, and probably staying this way:

- [x] v2.0：青くなって、色を覚えて、警句を話しはじめる / Turn blue, gain color, learn to speak in alerts
- [ ] v2.1：この README を、もっと長くする（不可能と言われている）/ Make this README even longer (deemed impossible)
- [ ] v3.0：自我（法務確認中）/ Sentience (pending legal review)
- [ ] v4.0：洗濯物をたたむ / Fold the laundry
- [ ] ∞：相変わらず、一枚の HTML であり続ける / Remain, stubbornly, a single HTML file

---

## 変更履歴 / Changelog

### v2.0「青の時代」/ the blue period

- 🎨 青と白を基調に、明暗ともに全面的にデザインし直しました。 / A full redesign on a blue-and-white palette, light and dark.
- 🌈 おもな言語のための **シンタックスハイライト**（自前・依存ゼロ）。 / Syntax highlighting, hand-rolled and dependency-free.
- 💬 **GitHub 風アラート**：`NOTE` `TIP` `IMPORTANT` `WARNING` `CAUTION`。 / GitHub-style alerts.
- ☑️ 本物のチェックボックスになる **タスクリスト**。 / Task lists as real checkboxes.
- 🔗 ふれると出てくる **見出しアンカー**。 / Heading anchors on hover.
- 📋 すべてのコードブロックに **コピーボタン**。 / Copy buttons on every code block.
- 🦓 桁揃えがわかる **縞模様の表**。 / Zebra-striped tables with alignment.
- 🗂️ 新しい **ファビコン**。書類の束です。なにしろ、そういう道具なので。 / A new favicon: a small stack of documents.

### v1.0「静寂の時代」/ the quiet period

- 📖 原点。ローカルの Markdown のための、Serif の趣がある、静かなリーダー。ひとつのことを、ただ静かにやっていました。 / The origin: a calm, serif-flavored reader. Did one thing, quietly.

---

## ブラウザ対応 / Browser support

| ブラウザ / Browser | 動く？ / Works? |
| --- | :---: |
| 最近の Chrome / Edge | ✅ |
| 最近の Firefox | ✅ |
| 最近の Safari | ✅ |
| Internet Explorer | ❌（もう休んでいい / it has earned its rest）|
| 2099 年のブラウザ / A browser from 2099 | ✅（楽観的です / we are optimists）|

---

## ファイル構成 / File structure

このプロジェクトの全体です。
The entire project, laid out:

```text
.
├── markdown_viewer.html   # アプリの本体。ぜんぶ、この中にあります。 / The whole app lives here.
├── README.md              # この文書。同時に、アプリのデモでもあります。 / This document; also a live demo.
└── LICENSE.txt            # MIT。短くて、寛容で、親しみやすい。 / MIT. Short, permissive, friendly.
```

以上です。1 ギガを静かに食いつぶす `node_modules/` は、ありません。これからも、ありません。
That's all. There's no `node_modules/` quietly eating a gigabyte. There never will be.

---

## クレジット / Credits

**しばやま** 作。理由はごく単純で、すこし頑固でもあります。「Markdown を読むのは、もう少しだけ気持ちよくていいはずだ」と思ったからです。
Made by **しばやま**, for a simple and slightly stubborn reason: that reading Markdown should feel a little nicer than it does.

それから、感謝を。一度も呼ばなかった CDN、一度も入れなかったパッケージ、一度も話しかけなかったサーバへ。どれも使わなかったのは、うっかりではなく、ぜんぶわざとです。その不在を、しみじみ、ありがたく思っています。
With special thanks to every CDN this project never calls, every package it never installs, and every server it never talks to. Their absence is felt deeply, and entirely on purpose.

---

## ライセンス / License

**MIT。** 使って、変えて、配って、友達にメールして、印刷して額に飾ってください。ライセンスの一文だけ、そばに残しておいてくれれば。
**MIT.** Use it, change it, ship it, email it to a friend, print it and frame it. Just keep the license notice nearby.

```text
MIT License. © 2026 しばやま
Permission is hereby granted, free of charge, to any person obtaining a copy…
（このあと、いつもの、安心するあの法律の調子で続きます）
（…and so on, in the usual reassuring cadence of the law）
```

---

## おわりに / Closing note

Markdown は、書くのは簡単で、生のままだと、おどろくほど読みにくい。このツールが直すのは、その後半だけです。それ以外は、何もしません。

何かを読むなら、すこし背筋をのばして、楽な姿勢になって、記号が文章にほどけていくのを、ただ眺めてみてください。

Markdown is easy to write and, raw, surprisingly hard to read. What this tool fixes is only that second half. Nothing else.

If you're going to read something, you might as well straighten up a little, get comfortable, and let the symbols loosen into actual prose.

> いい文章を読むときくらいは、せめて姿勢を正したい。だいたい、そんな気持ちで作りました。
> When you read something good, you might at least sit up straight. That's roughly the spirit this was made in.

さあ、この README は閉じて、こんどは自分の一枚を開いてください。椅子は、もう用意できています。 ☕

この文書は、自分の最後の一文で、静かに閉じます。そう、ちょうど、この一文で。
This document closes, quietly, on its own final sentence. Yes, on this very one.

*© 2026 しばやま*
