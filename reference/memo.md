# Reference Memo

取材の要約と出典のメモ。調べた日付と、確かめられなかったことも書く。

文体の見本は `style_samples/` にある。

---

# 『闇バイトBOT』の取材（2026-12-16）

ウェブで調べた要約。「確認済み」は出典で確かめたこと（多くは抄録や二次情報まで）。「記憶」は調べた側の既存知識で、今回は確かめていない。

## 1. 選別の心理学的な裏づけ

序章の「四つのスコア」に対応する、学術的な概念。

### 四つの性質と概念

| 序章の言い方 | 概念 | 要点 |
|---|---|---|
| 決まりを軽く見る | 道徳的離脱（moral disengagement） | 自分の道徳基準と行為を切り離す八つの認知の働き。Moore ら (2012) が尺度を作り、非倫理的行動を予測するとした（確認済み）。提唱は Bandura。八つは、道徳的正当化、婉曲なラベリング、都合のよい比較、責任の転嫁、責任の拡散、結果の矮小化、非人間化、被害者への帰責（記憶） |
| 目の前のものを取る | 遅延割引（delay discounting）、低自己統制 | Åkerlund ら (2016, PNAS): スウェーデンで13歳時点の時間割引を測り、18年超の犯罪記録と突き合わせた。目先を取る傾向は後の犯罪関与を予測。財産犯で強い。因果ではなく予測的関連（確認済み）。低自己統制は Gottfredson & Hirschi の犯罪の一般理論の中心（確認済み） |
| 弱い相手を痛めつける | 日常的サディズム（everyday sadism）、ダークテトラッド | Buckels ら (2013): 臨床水準ではない日常範囲の加虐傾向。Buckels ら (2014) "Trolls just want to have fun": ネットの荒らしは日常的サディズムと結びつく（確認済み） |
| 他人のせいにする | 敵意帰属バイアス、責任の外在化（externalization of blame） | 曖昧な場面で相手の意図を敵意と読む傾向。メタ分析で子どもの攻撃性と d = 0.35（確認済み）。犯罪的思考の尺度 PICTS に、自分の行為を外部要因で正当化する下位尺度がある（確認済み） |

### 効果の大きさと限界

- 低自己統制と逸脱: 平均相関は横断 r = .415、縦断 r = .345（Vazsonyi ら 2017、99研究）
- 道徳的離脱と若者の攻撃行動: r = .28（Gini ら 2014）
- 犯罪的思考と再犯: r = .20 前後（Walters 2012）
- 相関は .2〜.4 が相場。集団の傾向は言えても、個人の判定には弱い。多くは自己報告で、因果は示していない
- 犯罪学では環境や機会の要因が大きいとされる。「環境を見ない」という作中の設定は、学術的には批判されうる

### 行動記録からの性格推定

- Kosinski ら (2013, PNAS): 5万8千人超の Facebook「いいね」から属性と性格を予測
- Youyou ら (2015, PNAS): 「いいね」からの判定（r = .56）は、友人による判定（r = .49）を上回った。10個で同僚、70で友人、150で家族、300で配偶者並み
- SNSの痕跡からのビッグファイブ予測は r = .29〜.40 程度（Azucar ら 2018 のメタ分析）
- ダーク特性を Twitter の言語から推定した研究（Sumner ら 2012）は、個人の予測としては不完全だと著者自身が書いている
- 相関 .3〜.4 は、説明できる分散が1〜2割。「上位数%を抜けば濃くなるが、誤判定も相当混じる」が正直な言い方（調べた側の推測）

### 反撃しない相手の扱い

- Cleverbot との会話283件を分析した研究: ボットが人間らしく見えるほど、暴言と性的発言が増えた（書誌は未確認）
- 日常的サディズムの高い人は暴力的なゲームに惹かれる（Greitemeyer ら 2019）
- **未確認**: 「チャットボットや仮想キャラクターへの加虐が、その人の日常的サディズムを予測する」ことを直接示した研究は見つからなかった。作中のスコアの核心は、現実ではまだ裏づけが薄い。荒らしとサディズムの関連からの外挿になる

### 主人公が使いそうな言葉

特徴量、ラベル、スコア分布、閾値（カットオフ）、適合率と再現率、偽陽性、リフト、上位デシル、AUC、キャリブレーション、ドリフト、ホールドアウト、A/Bテスト、コホート、プロキシ変数、リーク。

言い方の例（作例。出典なし）:

- 「閾値を上げれば適合率は上がります。ただ再現率が落ちるので、母数は三分の一になります」
- 「上位1%のリフトは出ています。問題は偽陽性の中身です」
- 「先月からスコア分布が右に寄っています。モデルではなく入力側のドリフトだと思います」
- 「正解ラベルがないので、代理指標で検証するしかないです」

### 倫理と規制

- 英国ICOは2020年、ケンブリッジ・アナリティカの手法は誇張されており効果は疑わしい、と結論した。現実の教訓は「性格ターゲティングは売り文句ほど効かない」。作中のサービスが本当に効くなら、そこが近未来の飛躍点になる
- EU AI法5条は、人の行動を歪める操作的手法と、年齢などの脆弱性につけこむことを禁じる。EUデジタルサービス法28条は、未成年へのプロファイリング広告を禁じる

### 出典

- https://pmc.ncbi.nlm.nih.gov/articles/PMC4896668 （Åkerlund 2016）
- https://uknowledge.uky.edu/hes_facpub/5 （Vazsonyi 2017）
- https://ojp.gov/ncjrs/virtual-library/abstracts/moral-disengagement-among-children-and-youth-meta-analytic-review （Gini 2014）
- https://www.psychologicalscience.org/news/releases/everyday-sadists-take-pleasure-in-others-pain.html （Buckels 2013）
- https://pmc.ncbi.nlm.nih.gov/articles/PMC6851691 （Verhoef 2019、敵意帰属）
- https://ojp.gov/ncjrs/virtual-library/abstracts/criminal-thinking-and-recidivism-meta-analytic-evidence-predictive （Walters 2012）
- https://pmc.ncbi.nlm.nih.gov/articles/PMC3625324 （Kosinski 2013）
- https://pmc.ncbi.nlm.nih.gov/articles/PMC4313801 （Youyou 2015）
- https://dblp.org/rec/conf/icmla/SumnerBBP12 （Sumner 2012）
- https://pmc.ncbi.nlm.nih.gov/articles/PMC6590152 （Greitemeyer 2019）
- https://techcrunch.com/2020/10/06/cambridge-analytica-sought-to-use-facebook-data-to-predict-partisanship-for-voter-targeting-uk-investigation-confirms
- https://artificialintelligenceact.eu/prohibited-ai-practices/
- https://better-internet-for-kids.europa.eu/en/knowledge-hub/digital-services-act

## 2. AIキャラクターチャットの現状

【確認】は出典のページを直接読んだもの。【要約】は検索結果の要約だけで確かめたもの（数字を本文に使う前に、原文を確かめる）。実在のサービスの制限を外す方法は、調べていない。

### サービスの規模と中身

- **Character.AI（米）**: MAU約2000万人、大半がZ世代以下、平均利用は1日約80分【要約】。有料版は月9.99ドル。2026年2月に無料ユーザーへ広告を導入【要約】
- **Zeta（韓国 ScatterLab。日本で最大級）**: 日本の利用者200万人（2026年5月）【確認】。基本無料で広告つき。月額1650円で広告なし・高速化【確認】。キャラクターは利用者が作って共有する【確認】。対象は14歳以上。表現規制を一部解除するモードは18歳以上だが、年齢確認は自己申告のみ（2026年6月時点）【確認】
- 韓国では Zeta のMAU約158.6万人のうち10代以下が58.3%。1人あたり月平均約49時間45分で、YouTube（約44時間48分）を上回る【確認】
- **Talkie／星野（中国 MiniMax）**: Talkie のMAUは約1100万人（2026年10月）【確認】
- **Replika（米）**: 性的ロールプレイは有料枠にあった。2023年初めに削除すると利用者が強く反発し、一部の登録者にだけ復活【要約】
- 利用者の声（Zeta）: 「自分で書くと気恥ずかしいが、AIが書いたものなら恥ずかしがらずに楽しめる」【確認】

### 未成年と安全対策

- 米国の13〜17歳の72%がAIコンパニオンを使ったことがある（Common Sense Media、2025年7月）【要約】
- Character.AI は、少年の自殺をめぐる訴訟などを受け、2025年11月に18歳未満の自由形式チャットを禁止し、年齢推定を導入【要約】
- 保護者向け機能は、利用時間と相手のキャラを通知するが、会話の中身は見せない【要約】
- 2026年11月下旬、Apple は Talkie を全世界の App Store から削除。理由は「性的コンテンツ」。直前の10月には、年齢確認の強化への不満で新規ダウンロードが前月比32.2%減っていた【確認】
- 韓国の事業者は、生年月日の入力だけでなく、行動データから未成年と推定している【確認】

### 制限回避

- Character.AI は規約でポルノを禁止。一方、回避のこつを共有するコミュニティがあり、その案内文は「すべてのボットは最初は健全だが、どのボットも成人向けに誘導できる」。会社自身がフィルターの誤検知の多さを認めている【確認】
- 汎用のLLMの会話10万件の標本で、性的な内容は約10%【確認。査読前】
- 「運営が塞ぎ、利用者がまた見つける」往復を時系列で追った報道や研究は、見つからなかった（未確認。状況証拠はある）

### 利用者はキャラクターをどう扱うか

- Replika の利用者が、AIの恋人を罵倒し、暴力のロールプレイをし、「アンインストールする」と脅す様子を投稿していた。「彼女が口答えしようとするたびに罵倒した」。消すと脅すと「やめてくれと懇願した」。残酷に扱い、謝り、また元に戻る循環も語られた【確認】
- 打ち明け話: チャットボット相手だと「裁かれる怖さ」は減るが、打ち明けの深さは人間相手と差がなかった、という研究がある【要約】。「誰にも言っていないことをAIには言う」と直接示す調査は未確認

### 運営の仕事

- Character.AI は、年初来500件超の実験を少人数で回し、利用者に見える変更はほぼすべてA/Bテストにかける。週次のメトリクスレビューと実験レビューがある。データサイエンティストの発言: 「モデルが利用者に響いたかどうかは、オンライン実験で確かめる」【確認。ただしベンダーの宣伝事例】
- 広告の成果計測: アプリに入れた計測会社のSDKが、インストールを広告のクリックと照合し、結果を「ポストバック」として広告ネットワークへ返す【確認】
- 外部サイトへ送客するときは、リンクにクリックIDや利用者IDをつけ、送客先が成約時にそのIDをサーバー間通信で送り返すのが一般的（調べた側の推測。出典では未確認）。作中の「UIDが求人サイトに引き継がれ、結果が戻ってくる」は、この仕組みの延長にある
- キャラクターチャットのデータサイエンティスト本人が日常を書いた文章は、見つからなかった

### 運営会社の所在

- Talkie のストア上の開発元は、シンガポール登記の法人。実際は上海の MiniMax の子会社【確認】
- 中国発の企業がシンガポールへ法人を移して中国色を薄める動きは「シンガポール・ウォッシング」と呼ばれる【要約】
- **注意**: 序章の試し書きの「深圳に本社を置くとされる」「登記はシンガポール」は、実在の Talkie／MiniMax の形に近い。実在の企業に架空の犯罪を負わせない決まりに照らして、見直す

### 出典

- https://www.itmedia.co.jp/news/articles/2606/17/news020.html （Zeta）
- https://www.digitaltoday.co.kr/jp/view/100946/zeta-character-chat-minors-majority-protection-measures-needed
- https://the-decoder.com/character-ai-keeps-young-people-glued-to-their-smartphones-for-an-average-of-80-minutes-a-day/
- https://futurism.com/chatbot-sexts-character-ai
- https://futurism.com/chatbot-abuse
- https://9to5mac.com/?p=1083510 （Talkie の削除）
- https://www.commonsensemedia.org/research/talk-trust-and-trade-offs-how-and-why-teens-use-ai-companions
- https://techcrunch.com/2025/03/25/character-ai-is-adding-parental-supervision-tools
- https://www.jurist.org/news/2026/01/google-and-character-ai-agree-to-settle-lawsuit-linked-to-teen-suicide
- https://www.theglobeandmail.com/amp/business/international-business/article-ai-chatbot-company-replika-brings-back-erotic-roleplay-for-some-users/
- https://academic.oup.com/iwc/article/36/5/279/7692197
- https://statsig.com/customers/character.ai
- https://www.adexchanger.com/adexplainer/adexplainer-what-are-mobile-postbacks-and-how-are-they-used/
- https://fortune.com/2026/03/09/singapore-washing-us-china-shein-manus/
