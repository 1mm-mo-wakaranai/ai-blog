---
title: "【Claude】Apple Watchで話しかけられるように 無料プランもOK・必要なのはwatchOS 26とiPhone"
date: 2026-12-05
tags: ["Claude", "Apple Watch", "音声", "初心者向け"]
description: "Anthropicは12月1日、ClaudeのApple Watch版を公開しました。無料プランをふくむ全プランで、手首に話しかけるだけで音声で会話できます。必要な機種（watchOS 26以降）、始め方、iPhoneなしで使える条件、できないことを、日本のApp Storeの情報もあわせてまとめました。"
answer: "Anthropicは2026年12月1日（米国時間）、**ClaudeのApple Watch版**を公開しました。**無料プランをふくむ全プラン**で使え、手首に**話しかけるだけで音声で会話**できます。必要なのは**watchOS 26以降のApple Watch**（Series 6以降、SE 第2世代以降、Ultra全モデル）と、**最新版のClaudeアプリを入れたiPhone**です。一度サインインすれば、Wi-Fiか携帯回線につながっていれば**iPhoneが近くになくても**使えますが、**約14日ごとにiPhoneの近くで再サインイン**が必要です。12月5日に日本のApp Storeの情報を確かめると、iPhone版Claude（1.261202.19、12月3日更新）の対応機種に**Apple Watchが入っていました**。"
checked: "2026-12-05"
faq:
  - q: "無料プランでも使えますか？"
    a: "使えます。無料プランをふくむすべてのプランが対象です。Enterpriseプランだけは、最初はオフになっていて、組織の管理者がオンにすると使えます。"
  - q: "どのApple Watchで使えますか？"
    a: "watchOS 26以降のApple Watchです。Appleによると、watchOS 26はApple Watch Series 6以降、SE（第2世代）以降、Ultraの全モデルで使えます。ペアリングしたiPhoneも必要です。"
  - q: "iPhoneを家に置いて出かけても使えますか？"
    a: "Apple WatchがWi-Fiか携帯回線につながっていれば使えます。ただし約14日ごとに、iPhoneの近くでもう一度サインインする必要があります。"
  - q: "画面に文字は出ますか？"
    a: "音声で会話するアプリで、画面にはClaudeが「聞いている」「考えている」「話している」のどれかが表示されます。"
  - q: "予定やリマインダーを作れますか？"
    a: "読むことはできますが、Apple Watchから予定やリマインダーを作ったり変えたりはできません。位置情報が使えるのは個人向けプランだけです。"
draft: false
cover:
  image: "images/cover.png"
  alt: "Claude Apple Watchで話しかけられるように"
  relative: true
  hidden: false
---
## この記事で分かること
{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
ClaudeがApple Watchで使えるようになったって！無料のままでも使えるの？
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
使えるよ。12月1日に出たアプリで、手首に話しかけるだけなんだ。ただ、古いApple Watchだと使えないし、2週間に1回くらいiPhoneの近くでサインインし直す必要がある。条件と始め方をまとめるね。
{{< /chat >}}
![ClaudeのApple Watch版のポイント](images/point-overview.png)

こんな疑問はありませんか？
- 自分のApple Watchで使える？
- どうやって始めるの？
- iPhoneがなくても使える？

この記事は、Claudeのヘルプ「[Apple Watch で Claude を使用する](https://support.claude.com/ja/articles/18637277-apple-watch-%E3%81%A7-claude-%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B)」と、[CNET Japanの記事](https://japan.cnet.com/article/35255718/)をもとにまとめています（2026年12月5日に確認）。筆者はApple Watchを持っていないため、実際の画面ではまだ試せていません。

## ClaudeのApple Watch版とは
| 項目 | 内容 |
|------|------|
| 公開 | 2026年12月1日（米国時間） |
| 対象プラン | **無料をふくむ全プラン**（Enterpriseは管理者がオンにしたとき） |
| 必要なもの | **watchOS 26以降**のApple Watch＋ペアリングしたiPhone（Claudeアプリは最新版） |
| 使い方 | **音声で会話**。画面には「聞いている・考えている・話している」が出る |
| iPhoneなし | Wi-Fiか携帯回線があればOK。**約14日ごとにiPhoneの近くで再サインイン** |

watchOS 26が使えるのは、**Apple Watch Series 6以降、SE（第2世代）以降、Ultraの全モデル**です（Appleの案内）。

{{< ad >}}

## 日本のApp Storeで確かめてみた
2026年12月5日に、このパソコンから、日本のApp Storeの情報をAppleの検索API（iTunes Search API）で取り出して確かめました。

```powershell
$r = Invoke-RestMethod "https://itunes.apple.com/search?term=claude%20anthropic&country=jp&entity=software&limit=5"
$r.results | ForEach-Object { $_.trackName, $_.version, $_.currentVersionReleaseDate, (($_.supportedDevices -join ',') -match 'Watch') }
```

結果をまとめると、次の通りです。

| アプリ | バージョン | 更新日 | Apple Watch対応 |
|------|------|------|------|
| **Claude by Anthropic** | 1.261202.19 | 2026年12月3日 | **あり** |
| Claude Duet by Anthropic | 1.261202.19 | 2026年12月3日 | なし |
| ChatGPT | 1.2026.328 | 2026年12月1日 | なし |
| Google Gemini | 1.2026.4770304 | 2026年12月3日 | なし |

- 日本のApp Storeでも、**iPhone版Claudeの対応機種にApple Watchが入っていた**
- Apple Watch版は別のアプリではなく、**iPhone版Claudeに入っている**ので、iPhoneのClaudeを更新すればOK
- [日本でも始まったClaude Duet](/posts/claude-duet-japan-waitlist/)のアプリは、Apple Watchには対応していなかった

{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
別のアプリを探さなくていいんだね。
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
そう。iPhoneのClaudeを最新にすれば、Watchにも入れられるよ。
{{< /chat >}}

## 始め方
![Apple WatchでClaudeを始める流れ](images/step-setup.png)

### ステップ1: iPhoneのClaudeを最新にしてサインイン
App StoreでiPhoneのClaudeアプリを更新して、サインインしておきます。

### ステップ2: Apple WatchにClaudeを入れる
Apple WatchにClaudeが出てこないときは、iPhoneの［**Watch**］アプリから入れます。

### ステップ3: iPhoneの近くでClaudeを開く
iPhoneを近くに置いて、Apple WatchでClaudeを開くと、**自動でサインイン**します。新しいApple Watchが追加されたことを知らせるメールが届きます。

### ステップ4: 話しかける
［**新しいセッション**］をタップして話しかけます。最近の会話を選んで、続きを話すこともできます。

## できること・できないこと
### できること
- 会話中に、ミュート、音量、会話の終了ができる
- 設定で、**声・言語・話す速さ・モデル**を変えられる
- Claudeがメッセージを送るなどの操作をするときは、**Watchに確認のカード**が出る（「1回だけ許可」「常に許可」「許可しない」）
- iPhoneのClaudeの［設定］→［コネクタ］で選んでいれば、**位置情報・カレンダー・リマインダーを読める**

### できないこと・注意
- Watchから**予定やリマインダーを作ったり変えたりはできない**
- カレンダーを読めるのは、iPhoneのClaudeで**すべてのカレンダーを選んでいるとき**だけ
- **位置情報はTeam・Enterpriseプランでは使えない**
- 音楽や電話で会話が止まったら、［**再開**］をタップする
- 「常に許可」を選ぶと、その設定は**Claudeを使うすべての場所**に効く

### Watchをなくしたら
Watchのセッションを終わらせてから、「探す」でApple Watchを紛失としてマークします。ヘルプは、**Watchにパスコードを設定し、手首検出をオンにしておく**ことをすすめています。

{{< faq >}}

{{< chat name="初心者ちゃん" icon="/images/rin-icon.png" direction="left" >}}
iPhoneのClaudeを最新にして、Watchで［新しいセッション］。2週間に1回はiPhoneの近くでサインイン、だね！
{{< /chat >}}
{{< chat name="全知全能くん" icon="/images/zenchi-icon.png" direction="right" >}}
その通り。Watchのパスコードも忘れずに設定しておこうね。
{{< /chat >}}

## まとめ
- ClaudeのApple Watch版が12月1日に公開。無料プランをふくむ全プランで使える
- watchOS 26以降（Series 6以降、SE 第2世代以降、Ultra全モデル）とiPhoneが必要
- 日本のApp Storeでも、iPhone版Claude（1.261202.19）がApple Watchに対応していた
- Wi-Fiか携帯回線があればiPhoneなしでも使えるが、約14日ごとに再サインインが必要
- 予定やリマインダーは読むだけ。メッセージ送信などはWatchで確認してから

---
### あわせて読みたい
- [【Claude Duet】日本でも使えるように 招待はウェイトリスト順・Pro/Max/Ultraだけ 上限リセットは12/15まで](/posts/claude-duet-japan-waitlist/)
- [【Claude】作ったツールをWindows・Macのアプリにできる「Install as app」 無料プランもOK・「フルアクセス」は慎重に](/posts/claude-install-artifact-as-app/)
