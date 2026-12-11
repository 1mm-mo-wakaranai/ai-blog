---
title: "【Nano Banana 3】Geminiの画像が一部分だけ直せる・透明な背景もOK 無料版でも使える"
date: 2026-12-11
tags: ["Gemini", "画像生成", "Nano Banana", "初心者向け"]
description: "Googleは12月8日、画像AIの新しいモデル「Nano Banana 3」を公開しました。画像の中のものを1つだけ選んで直したり、背景が透明な画像を作ったりできます。Geminiアプリでは無料版をふくむ18歳以上の全員が使えます。できること、プランごとのちがい、新しくなった画面の使い方を、日本のApp Storeの更新内容とあわせてまとめました。"
answer: "Googleは2026年12月8日（米国時間）、画像を作って直すAIの新しいモデル**Nano Banana 3**を公開しました。画像の中の**ものを1つだけ選んで直す**、画像を**背景・もの・文字のレイヤーに分ける**、**背景が透明な画像**を作る、といったことができます。Geminiアプリでは**無料版をふくむ18歳以上の全員**が使えます。一度に作れる枚数は、無料版などが**最大4枚**、Google AI ProとUltraが**最大10枚**です。12月11日に日本のApp Storeを確かめると、iPhone版Gemini（1.2026.4870302、12月8日更新）の更新内容の1行目に「NANO BANANA 3 新登場」と書かれていました。"
checked: "2026-12-11"
faq:
  - q: "無料版でも使えますか？"
    a: "使えます。Geminiアプリでは、無料版をふくむ18歳以上のすべての人が使えます。ただし、使える回数はプランによってちがいます。"
  - q: "一度に何枚作れますか？"
    a: "無料版などは一度に最大4枚、Google AI ProとGoogle AI Ultraは最大10枚です。"
  - q: "背景が透明な画像はどう使いますか？"
    a: "ステッカーやアイコン、資料に貼る素材などに使えます。背景を消す手間がいりません。"
  - q: "AIで作った画像だとわかりますか？"
    a: "目に見えない電子透かし「SynthID」と、作り方の記録「C2PA Content Credentials」が入ります。見た目では区別できませんが、ツールで確かめられます。"
  - q: "ドキュメントやスライドでも使えますか？"
    a: "Googleドキュメント・スライド・ドライブなどでも使えますが、対象はGoogle AI Pro・Ultraと一部のWorkspace有料プランで、今のところ英語だけです。"
draft: false
cover:
  image: "images/cover.png"
  alt: "Nano Banana 3 Geminiの画像が一部分だけ直せる"
  relative: true
  hidden: false
---
## この記事で分かること
{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
Geminiで作った画像、ちょっとだけ直したいのに、頼むと全体が変わっちゃうことがあったの。
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
12月8日に出た「Nano Banana 3」で、そこがよくなったんだ。画像の中のものを1つ選んで、そこだけ直せるようになったよ。無料版でも使えるから、できることを見ていこう。
{{< /chat >}}
![Nano Banana 3のポイント](images/point-overview.png)

こんな疑問はありませんか？
- 何がよくなったの？
- 無料版でも使える？
- どうやって使うの？

この記事は、Googleの公式ブログ「[Nano Banana 3 を発表：Gemini の画像作成・編集体験を一新](https://blog.google/intl/ja-jp/company-news/technology/nano-banana-3-gemini-app/)」と、[ITmedia NEWSの記事](https://www.itmedia.co.jp/news/article/2612/09/2000003851/)をもとにまとめています（2026年12月11日に確認）。

## Nano Banana 3でできること
| できること | くわしく |
|------|------|
| **一部分だけ直す** | 画像の中のものをタップや言葉で選んで、まわりはそのままで直せる |
| **レイヤーに分ける** | 1枚の画像を、背景・もの・文字に分けられる。ものの後ろにかくれた部分もAIがうめる |
| **透明な背景** | 背景のない画像をそのまま作れる（ステッカーやアイコン向き） |
| **色と文字の指定** | 色をカラーコード、文字をフォント名で指定できる |
| **何回直してもくずれにくい** | 直しをくり返しても、人物や構図、色や文字が変わりにくい |
| **大きいサイズ** | 1K・2Kで作り、最大8Kまで大きくできる |

{{< ad >}}

## プランごとのちがい
| プラン | 使えるか | 一度に作れる枚数 |
|------|------|------|
| 無料版（18歳以上） | 使える | 最大4枚 |
| Google AI Plus | 使える | 最大4枚 |
| **Google AI Pro・Ultra** | 使える | **最大10枚** |

使える回数の上限は、プランによってちがいます。Geminiアプリのほか、**Google検索のAIモード**や**Googleレンズ**、**Gemini Notebook**でも使えます。

## 日本のApp Storeで確かめてみた
2026年12月11日に、このパソコンから、日本のApp StoreのGeminiアプリの情報をAppleの検索API（iTunes Search API）で取り出しました。

```powershell
$a = (Invoke-RestMethod "https://itunes.apple.com/lookup?id=6477489729&country=jp").results[0]
$a.version; $a.currentVersionReleaseDate; $a.releaseNotes
```

```text
1.2026.4870302
2026-12-08T21:33:33Z
NANO BANANA 3 新登場。
デザインが一新された画像ギャラリー。…
```

- 日本のiPhone版Geminiは、**12月8日（日本時間では9日朝）**に更新されていた
- 更新内容の1行目が「**NANO BANANA 3 新登場**」
- ほかに、新しい画像ギャラリー、新しい編集画面、自分のスタイルを保存する機能、透明な背景が書かれていた

アプリを最新にすれば、日本でもすぐ使えるということです。

{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
日本のアプリにも、ちゃんと書いてあるんだね。
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
そう。画面がガラッと変わるから、最初はギャラリーから選ぶとわかりやすいよ。
{{< /chat >}}

## 使い方
![Nano Banana 3の使い方](images/step-use.png)

### ステップ1: Geminiアプリを最新にする
App StoreやGoogle Playで、Geminiアプリを更新します。

### ステップ2: ギャラリーから選ぶか、言葉で頼む
新しい**画像ギャラリー**から、テンプレートやスタイルを選べます。もちろん「〜の画像を作って」と頼んでもOKです。

### ステップ3: 直したいところを選ぶ
できた画像を開くと、**編集画面**になります。直したいものをタップするか、言葉で伝えると、そこだけ直せます。微調整、スタイルの変更、サイズの変更、消すこともできます。

### ステップ4: 自分のスタイルを保存する（お好みで）
数枚の参考画像や、好きな色・フォントを保存して、**カスタムスタイル**にできます。「@スタイル名」と書くだけで、次からも同じ雰囲気で作れます。人と共有することもできます。

## 気をつけたいこと
- 作った画像には、目に見えない電子透かし**SynthID**と、作り方の記録**C2PA Content Credentials**が入る。くわしくは[AI画像の見分け方の記事](/posts/ai-image-detection-c2pa-synthid/)で紹介しています
- Googleドキュメント・スライド・ドライブでの利用は、Google AI Pro・Ultraなどが対象で、**今は英語だけ**
- Geminiアプリは**18歳以上**が対象

ChatGPTの画像機能は、[ChatGPT Images 2.6の記事](/posts/chatgpt-images-2-6-gif/)で紹介しています。

{{< faq >}}

{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
アプリを最新にして、直したいところをタップ。透明な背景でステッカーも作れる、だね！
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
その通り。無料版でも使えるから、年賀状の素材づくりに試してみるのもいいね。
{{< /chat >}}

## まとめ
- Googleは12月8日、画像AIの新しいモデルNano Banana 3を公開
- 一部分だけ直す、レイヤーに分ける、透明な背景、色やフォントの指定ができる
- Geminiアプリでは無料版をふくむ18歳以上の全員が使える。一度に最大4枚（Pro・Ultraは10枚）
- 日本のiPhone版Geminiも12月8日に更新され、「NANO BANANA 3 新登場」と書かれていた
- 作った画像にはSynthIDとC2PAの記録が入る

---
### あわせて読みたい
- [【ChatGPT Images 2.6】写真や絵がGIFアニメに！無料でも使える・参照画像の保存も](/posts/chatgpt-images-2-6-gif/)
- [【Gemini 4 Hydrogen】速くて安い新モデル 無料版でも使える？検索・アプリでの使われ方まとめ](/posts/gemini-4-hydrogen/)
