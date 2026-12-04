---
title: "【Claude Duet】日本でも使えるように 招待はウェイトリスト順・Pro/Max/Ultraだけ 上限リセットは12/15まで"
date: 2026-11-27
tags: ["Claude", "AIエージェント", "初心者向け"]
description: "Anthropicの「自分から動くAIアシスタント」Claude Duetの研究プレビューが、11月26日から日本でも始まりました。対象はPro・Max・Ultraプランで、ウェイトリストに登録した人から順に招待されます。始め方、使える条件、利用上限のリセット（12月15日まで）、まだできないことをまとめました。"
answer: "Anthropicは2026年11月25日（米国時間）、**Claude Duet**の研究プレビューを**日本**、インド、ブラジル、インドネシアに広げました。日本では**11月26日から**、ウェイトリスト（順番待ちリスト）に登録している**Pro・Max・Ultra**プランの人に**招待**が届き始めています。**無料プランでは使えません**。11月27日に公式の製品ページを確かめると、対象国に**Japan**が入っていました。追加料金はありませんが、**ふだんのClaudeと同じ利用上限**を使います。研究プレビューの間は、上限を**全部リセット**できる権利が、Proは**3回**、MaxとUltraは**1回**もらえ、使わなかった分は**12月15日**で消えます。"
checked: "2026-11-27"
faq:
  - q: "無料プランでも使えますか？"
    a: "使えません。対象はPro・Max・Ultraプランです。Teamプランは、管理者が使えるように設定できるよう順次対応中で、Enterpriseプランはまだ対象外です。"
  - q: "登録すればすぐ使えますか？"
    a: "すぐとはかぎりません。ウェイトリストに登録した人から、順番に招待メールが届きます。届く日は決まっていません。"
  - q: "スマホのClaudeアプリで使えますか？"
    a: "Claude Duetは、ふだんのClaudeとは別のアプリ（iPhone・Android）です。パソコンでは、ブラウザのclaude.aiから使えます。"
  - q: "上限のリセットとは何ですか？"
    a: "使い切った利用上限を、すぐに元に戻せる権利です。研究プレビューの間だけ、Proは3回、MaxとUltraは1回使えます。設定の［使用状況］から使えて、使わなかった分は12月15日で消えます。"
  - q: "勝手にメールを送ったりしませんか？"
    a: "メッセージの送信、支払い、署名、削除の前には、内容を見せて承認を待ちます。株などの売買や口座間のお金の移動は、承認してもできません。"
draft: false
cover:
  image: "images/cover.png"
  alt: "Claude Duet 日本でも使えるように"
  relative: true
  hidden: false
---
## この記事で分かること
{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
前に「日本ではまだ使えない」って言ってたClaude Duet、日本でも始まったって本当？
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
本当だよ。11月26日から、日本のPro・Max・Ultraの人に招待が届き始めたんだ。ただ、ウェイトリストに入っていないと招待は来ないし、無料プランは対象外。始め方と注意点をまとめるね。
{{< /chat >}}
![Claude Duet 日本開始のポイント](images/point-overview.png)

こんな疑問はありませんか？
- 自分のプランで使える？
- どうすれば始められる？
- お金や利用上限はどうなる？

この記事は、[Claude Duetの公式製品ページ](https://claude.com/product/claude-duet)、Claudeのヘルプ「[Get started with Claude Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)」、AnthropicのKaran Ahuja氏のX投稿を伝えた[Corrienteの記事](https://corriente.jp/anthropic-claude-duet-japan-research-preview/)をもとにまとめています（2026年11月27日に確認）。

Claude Duetそのものの説明（何ができるか、安全のしくみ）は、[10月の記事](/posts/claude-duet-japan/)でくわしく書いています。

## 何が変わったの？
| 項目 | 10月の記事のとき | 11月26日から |
|------|------|------|
| 使える国 | 米国だけ | 米国、**日本**、インド、ブラジル、インドネシア |
| 対象プラン | Pro・Max | **Pro・Max・Ultra** |
| Teamプラン | 対象外 | 管理者が使えるように設定できる（順次） |
| Enterprise | 対象外 | 対象外 |
| 始め方 | ウェイトリストから招待 | 同じ（**招待は順番**） |

{{< ad >}}

### 公式ページで確かめてみた
2026年11月27日に、このパソコンからClaude Duetの公式製品ページを開いて、対象の書き方を確かめました。

```powershell
(Invoke-WebRequest -UseBasicParsing https://claude.com/product/claude-duet).Content -match 'Available in[^<]+'
$Matches[0]
```

```text
Available in Pro, Max, and Ultra plans in the US, India, Indonesia, Brazil &amp; Japan.
```

- 製品ページには「**Japan**」がはっきり書かれていた
- 一方、ヘルプの「Get started with Claude Duet」は、この日の検索結果ではまだ「**米国の**Pro・Max・Ultra」という書き方のまま
- ヘルプの更新が追いついていないだけと考えられますが、最新の対象は**製品ページ**で確かめるのが確実です

{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
ページによって書いてあることがちがうこともあるんだね。
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
始まったばかりのときはよくあるよ。製品ページと担当者の発表がそろっているから、日本が対象なのはまちがいないね。
{{< /chat >}}

## 始め方
![Claude Duetを始める流れ](images/step-start.png)

### ステップ1: ウェイトリストに登録する
[公式の製品ページ](https://claude.com/product/claude-duet)で［Join the waitlist］を選び、**Claudeアカウントと同じメールアドレス**を入れます。プランとスマホの種類を選んで送ります。

### ステップ2: 招待メールを待つ
招待は**順番**に届きます。いつ届くかは決まっていません。

### ステップ3: アプリを入れてサインインする
招待メールが届いたら、Claude Duetのアプリ（iPhone・Android）を入れて、Claudeアカウントでサインインします。招待のすぐあとは、使えるようになるまで数分かかることがあります。パソコンでは、ブラウザのclaude.aiから使えます。

### ステップ4: つなぐアプリを選ぶ
メールやカレンダーなど、見てほしいアプリをつなぎます。**最初は読むだけ・下書きだけ**のものから始めると安心です。

## 料金と利用上限
- 研究プレビューの間は、Pro・Max・Ultraに**追加料金なし**
- ただし、**ふだんのClaudeと同じ利用上限**を使う。毎朝のまとめや、数時間おきのチェックも上限に数えられる
- 研究プレビューの間は、上限を**全部リセット**できる権利がある

| プラン | リセットの回数 | 期限 |
|------|------|------|
| Pro | **3回** | 12月15日 |
| Max・Ultra | **1回** | 12月15日 |

リセットは、設定の［**使用状況**］から使えます。使わなかった分は**12月15日で消えます**。

## まだできないこと
ヘルプでは、研究プレビューの制限として次のことが書かれています。

- モデルは**Claude Opus 5.5**だけで、選べない
- Claude Duetがブラウザで作業している画面を、見たり代わったりできない
- アプリのチェックは数時間おきなので、急ぎの用件が間に合わないことがある
- 電話やSMSは使えない。株の売買や口座間のお金の移動は、承認してもできない
- チケットの予約のような**個人の用事はまだ得意ではない**

また、Claude Duetは他人が書いたメールなども読むため、そこに**AIをだます指示**（プロンプトインジェクション）がまぎれることがあります。ヘルプは、完全には防げないと書いています。送信や支払いの承認を出す前に、内容を自分の目で確かめてください。

Claudeで作ったツールをパソコンのアプリにする新機能は、[Install as appの記事](/posts/claude-install-artifact-as-app/)で紹介しています。

{{< faq >}}

{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
Proに入っていたら、まずウェイトリストに登録して招待を待つ。リセットは12月15日までに使う、だね！
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
その通り。つなぐアプリは少なめから始めて、慣れてから増やすといいよ。
{{< /chat >}}

## まとめ
- Claude Duetの研究プレビューが、11月26日から日本でも始まった
- 対象はPro・Max・Ultra。無料プランは対象外。Teamは管理者の設定で順次、Enterpriseはまだ
- ウェイトリストに登録した人から順に招待される
- 追加料金はないが、ふだんのClaudeと同じ利用上限を使う
- 上限のリセットはProが3回、Max・Ultraが1回。12月15日で消える

---
### あわせて読みたい
- [【Claude Duet】自分から動くAIアシスタントとは？日本で使える？](/posts/claude-duet-japan/)
- [【Claude】作ったツールをWindows・Macのアプリにできる「Install as app」 無料プランもOK・「フルアクセス」は慎重に](/posts/claude-install-artifact-as-app/)
