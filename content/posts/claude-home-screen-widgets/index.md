---
title: "【Claude】スマホのホーム画面に置くウィジェットを頼むだけで作れる Pro以上のベータ・iOS 26.4以降"
date: 2026-12-16
tags: ["Claude", "ウィジェット", "スマホ", "初心者向け"]
description: "Anthropicは12月14日、Claudeに頼むだけで、iPhone・iPad・Androidのホーム画面に置くウィジェットを作れる機能をベータ版で公開しました。対象はPro・Max・Ultraプランで、iOS 26.4以降かAndroid 12以降が必要です。できること、ホーム画面への置き方、利用量やできないことをまとめました。"
answer: "Anthropicは2026年12月14日（米国時間）、Claudeに頼むだけで**スマホのホーム画面に置くウィジェット**を作れる機能を、ベータ版で公開しました。対象は**Pro・Max・Ultraプラン**で、**無料プランでは作れません**。必要なのは**iOS 26.4以降のiPhone・iPad**か、**Android 12以降**のスマホです。次の会議の準備や、日付までのカウントダウンなど、ほしい内容を伝えるとClaudeが作ってくれます。Claudeを閉じていても、ふつう**15〜60分おき**に中身が新しくなります。今は**人と共有できない**ほか、健康やお金に関するコネクタの多くは使えません。12月16日に日本のApp Storeを確かめると、iPhone版Claudeは12月14日に1.261211.19へ更新されていました。"
checked: "2026-12-16"
faq:
  - q: "無料プランでも使えますか？"
    a: "使えません。今はPro・Max・Ultraプランのベータ版です。"
  - q: "どのスマホで使えますか？"
    a: "iOS 26.4以降のiPhone・iPadと、Android 12以降のスマホです。Claudeアプリを最新にする必要があります。"
  - q: "ウィジェットはいつ新しくなりますか？"
    a: "Claudeアプリを閉じていても、ふつう15〜60分おきに中身が新しくなります。そのぶん、プランの利用量を使うことがあります。"
  - q: "作ったウィジェットを友だちにあげられますか？"
    a: "今はできません。ウィジェットの共有には対応していません。"
  - q: "AndroidとiPhoneでちがいはありますか？"
    a: "Androidでは、ウィジェットの中でリストをスクロールしたり、直接文字を入れたり、壁紙に合わせて色を変えたりできます。"
draft: false
cover:
  image: "images/cover.png"
  alt: "Claude スマホのウィジェットを作れる"
  relative: true
  hidden: false
---
## この記事で分かること
{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
Claudeでスマホのウィジェットが作れるって聞いたの！ホーム画面に自分だけのものを置けるの？
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
そうなんだ。12月14日に出たベータ版で、「こんなのがほしい」と伝えると作ってくれるよ。ただ、ProかMaxかUltraのプランで、スマホのOSも新しいものが必要。条件と置き方を説明するね。
{{< /chat >}}
![Claudeのウィジェットのポイント](images/point-overview.png)

こんな疑問はありませんか？
- どんなウィジェットが作れるの？
- 自分のプランやスマホで使える？
- どうやってホーム画面に置くの？

この記事は、Claude公式の「[Make your own phone widgets with Claude](https://claude.com/resources/articles/make-widgets)」「[Ask Claude for a Home Screen widget](https://claude.com/changelog/home-screen-widgets-from-claude)」と、[ITmedia AI+の記事](https://www.itmedia.co.jp/aiplus/article/2612/15/2000004035/)をもとにまとめています（2026年12月16日に確認）。筆者は対象のプランとスマホで、まだ実際に作れていません。

## どんな機能？
| 項目 | 内容 |
|------|------|
| 公開 | 2026年12月14日（米国時間）、ベータ版 |
| 対象プラン | **Pro・Max・Ultra**（無料プランは対象外） |
| 必要なスマホ | **iOS 26.4以降**のiPhone・iPad、**Android 12以降** |
| 中身の更新 | Claudeを閉じていても、ふつう**15〜60分おき** |
| できないこと | **共有**、健康やお金に関するコネクタの多く |

ウィジェットは、ホーム画面に置く**小さな表示まど**のことです。天気やカレンダーのように、アプリを開かなくても中身がすぐ見られます。

{{< ad >}}

### 作れるものの例
Anthropicは、次のような例を紹介しています。

- 次のオンライン会議の**準備メモ**と、**参加ボタン**
- チームの発表日までの**カウントダウン**
- お店の表計算から、今日の**注文**を表示する
- ピックルボールの**点数ボード**

外のアプリの情報を使うときは、Claudeが**許可をたずねます**。ウィジェットからClaudeに頼みごとを送って、会議に必要な情報をまとめてもらうこともできます。

{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
推しのライブまでのカウントダウンも作れそう！
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
作れるよ。「〇月〇日まであと何日か、大きな数字で表示して」みたいに伝えればいいんだ。
{{< /chat >}}

## 日本のApp Storeで確かめてみた
2026年12月16日に、このパソコンから、日本のApp StoreのClaudeアプリの情報をAppleの検索API（iTunes Search API）で取り出しました。

```powershell
$a = (Invoke-RestMethod "https://itunes.apple.com/lookup?id=6473753684&country=jp").results[0]
$a.version; $a.currentVersionReleaseDate
```

```text
1.261211.19
2026-12-14T11:02:13Z
```

- 日本のiPhone版Claudeは、**12月14日（日本時間では同日夜）**に1.261211.19へ更新されていた
- [Apple Watch版の記事](/posts/claude-apple-watch/)で確かめた12月3日の1.261202.19より新しい
- 更新内容は「いくつかのバグを修正」とだけ書かれていて、ウィジェットの名前は出ていなかった

アプリそのものはiOS 18から入れられますが、ウィジェットを作るには**iOS 26.4以降**が必要です。

## ホーム画面への置き方
![ウィジェットを作って置く流れ](images/step-widget.png)

### ステップ1: Claudeアプリを最新にする
App StoreやGoogle Playで、Claudeアプリを更新します。

### ステップ2: ほしいウィジェットを頼む
チャットで「〜を表示するウィジェットを作って」と伝えます。表示したい内容や、大きさ・見た目も書くとイメージに近くなります。

### ステップ3: ホーム画面に置く
- **iPhone**：ホーム画面を長押し→［**編集**］→［**ウィジェットを追加**］→［**Claude**］を選ぶ
- **Android**：ホーム画面を長押し→［ウィジェット］から［Claude］を選ぶ

### ステップ4: 許可をたずねられたら確かめる
カレンダーなど、ほかのアプリの情報を使うときは、Claudeが許可をたずねます。必要なものだけ許可しましょう。

### Androidだけでできること
Androidでは、ウィジェットの中で**リストをスクロール**したり、**直接文字を入れたり**、**壁紙に合わせて色を変えたり**もできます。

## 気をつけたいこと
- 中身が自動で新しくなるので、そのぶん**プランの利用量を使う**ことがある
- 今は**人と共有できない**
- 健康やお金に関するコネクタの多くは**使えない**
- まだベータ版なので、見た目や動きが変わることがある

パソコンで使うツールを作るなら、[Install as appの記事](/posts/claude-install-artifact-as-app/)も参考になります。

{{< faq >}}

{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
Pro以上で、iOS 26.4以降。Claudeに頼んで、ホーム画面の［ウィジェットを追加］からClaudeを選ぶ、だね！
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
その通り。最初は1つだけ作って、利用量がどれくらい減るか見てみるといいよ。
{{< /chat >}}

## まとめ
- Anthropicは12月14日、Claudeに頼んでスマホのウィジェットを作れる機能をベータ公開
- 対象はPro・Max・Ultra。iOS 26.4以降かAndroid 12以降が必要
- Claudeを閉じていても、ふつう15〜60分おきに中身が新しくなる
- 日本のiPhone版Claudeも12月14日に1.261211.19へ更新されていた
- 共有はできず、健康やお金のコネクタの多くは使えない

---
### あわせて読みたい
- [【Claude】Apple Watchで話しかけられるように 無料プランもOK・必要なのはwatchOS 26とiPhone](/posts/claude-apple-watch/)
- [【Claude】作ったツールをWindows・Macのアプリにできる「Install as app」 無料プランもOK・「フルアクセス」は慎重に](/posts/claude-install-artifact-as-app/)
