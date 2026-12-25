<h1 align="center">Super Saiyan</h1>

<p align="center"><strong>雑に頼む。ゴールが化ける。</strong><br>指示を書くのが苦手な人のための、Claude用スキルです。</p>

<p align="center">
  <img src="assets/demo.webp" width="380" alt="Claudeに「部屋を片付けて」と頼み、「Go Super Saiyan.」を足すと、散らかった部屋の物が浮き上がって片付く動画">
</p>

<p align="center"><a href="README.md">English</a> · 日本語</p>

## 3秒で試す

入れなくても使えます。いつもの頼みの後ろに貼ってください。

```text
サイヤ人モードで。私がどんなに雑に頼んでも、1000倍すごいゴールに言い換えてから始めて。
```

## 何が変わるか

英語で試したときに、Claudeが実際に立てたゴールです（短くして訳しました）。

| 頼んだこと | Claudeの新しいゴール |
|---|---|
| 部屋を片付けて | 二度と散らからない部屋 |
| メールの返信を速くしたい | 返信をゼロから書くことがなくなる |
| 週1回の会議を短くして | 決めることだけを15分で。決めることがない週は中止 |
| cart.py の不具合を直して | 合計金額が、黙って間違うことがない |
| 英語が上手になりたい | 3か月後、頭の中で訳さずに30分話せる |

<p align="center">
  <img src="assets/email.jpg" width="49%" alt="Help me answer email faster. New goal: you never write a reply from scratch.">
  <img src="assets/meeting.jpg" width="49%" alt="Shorten our weekly meeting. New goal: decisions only, 15 minutes, cancelled if there is nothing to decide.">
  <img src="assets/bug.jpg" width="49%" alt="Fix the bug in cart.py. New goal: the total is never silently wrong.">
  <img src="assets/english.jpg" width="49%" alt="I want to get better at English. New goal: talk for 30 minutes without translating in your head.">
</p>

ゴールを見せたら、そのまま作業を始めます。[続きと、届かなかった点（英語）](EXAMPLES.md)

## 入れ方

ターミナルで実行します。

```bash
claude plugin marketplace add kgraph57/super-saiyan
claude plugin install super-saiyan@super-saiyan
```

Claude Codeを開き直して、こう打ちます。

```text
/super-saiyan 部屋を片付けて
```

## 3つの合言葉

| 言うこと | 起きること |
|---|---|
| **Go Super Saiyan** | 「それは無理でしょ」と言われる高さのゴールに変えて、すぐ始める |
| **Not enough** | 足りなかった点を1つ挙げ、そこを次の最低ラインにする |
| **Spirit bomb** | 作る役・調べる役・厳しい批評役が、1つのゴールに集まる |

## 仕組み

プログラムは入っていません。スキルは、Claudeが必要なときに読む「指示の文章」です。このスキルは、作業の前に1つだけ手間を足します。**頼みを書き直すこと**です。

1. **目的を読む。** 「片付けて」の裏には、たぶん「散らかった部屋で暮らすのに疲れた」があります。
2. **ゴールを上げる。** 今日だけ → 毎回 → 二度と起きない。
3. **新しいゴールを見せて、すぐ始める。** 返事は待ちません。
4. **見比べて直す。** 結果をゴールと並べ、足りない所を直します。
5. **どこまで届いたかを言う。** できなかったことも含めます。

**ゴールが大きいと何が変わるか。** 「片付けて」と頼むと、片付けの手順が返ってきます。「二度と散らからない部屋」がゴールになると、なぜ散らかるのかまで考える必要が出てきます。同じ頼みでも、解く問題が変わります。

**なぜ「Super Saiyan（スーパーサイヤ人）」か。** ドラゴンボールに出てくる、変身して何倍も強くなる戦士のことです。「同じ自分のまま、力だけ桁違いに」を一言で伝えるあだ名として使っています。Claudeに何をするかを伝えているのは、後に続く文か、入れたスキルのほうです。

**プロンプトとスキルの違い。** プロンプトは、貼ったその会話で効きます。スキルは入れたままにでき、「Not enough」「Spirit bomb」と、危ない操作の前で止まる決まりが加わります。

## しないこと

- 普通の質問を大げさにしません。
- 「ここだけ直して」と言われたら、ここだけ直します。
- 送信・公開・購入・契約・削除・本番への反映は、承認を取ってからにします。
- できたふりをしません。どこまで届いたかを最後に言います。

中身は[短いファイル1つ](skills/super-saiyan/SKILL.md)です。入れる前に読めます。

## もとの考え

- Claude Codeを作った **Boris Cherny** さんの[「難しすぎると思うことを頼む」](https://x.com/bcherny/status/2135821804933611812)
- pstackの作者 **Lauren Tan**（poteto）さんの[「頼み方は少し妄想じみているくらいに」](https://x.com/poteto/status/2126754224843473374)

私は東京の小児科医で、指示を書くのが得意ではありません。だから、雑な頼みのほうに働いてもらうことにしました。

## あなたのゴールも見せてください

笑ったゴール、うまくいったゴールを[ここに投稿](https://github.com/kgraph57/super-saiyan/issues/new?template=my-super-saiyan.yml)してください。

## ライセンス

[MIT](LICENSE)。自由に使い、直し、配れます。著作権表示とライセンス文は残してください。

<sub>非公式のファンメイドです。Anthropic、上のお二人、ドラゴンボールの権利者とは関係ありません。</sub>
