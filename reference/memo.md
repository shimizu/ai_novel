# Reference Memo

参照資料の要約・出典メモ。

## 自律型パーソナルAIエージェントの現状（2026年12月15日調査）

作中の相棒AI（Chatty、Muleなど）の描写の土台にするため、現実の自律型パーソナルAIエージェントの特徴を調べた。作中の派閥はこれらをそのまま写さない。共通する特徴を2030年代後半へ延長して使う。

注意: 出典の多くはニュース記事・レビューサイト・ブログで、日付や提供条件の細部は食い違いがある。具体的な仕様は各社の公式ページを正とする。

### 主な製品

| 製品 | 提供元 | 時期 | 要点 |
|---|---|---|---|
| Muse | Meta | 2026年9月8日公開 | 長時間のタスクを代行する個人向けエージェント。サイト閲覧、アプリ連携、メール送信、購入、フォーム入力。アプリを閉じても動き続ける。専用の仮想マシン上で動く。9月23日にリアルタイムのアバター、macOSアプリ操作、エージェント専用メールアドレスを追加。無料枠と月20ドル・100ドルのプランがあると報じられた。9月21日にAmazonが自社サイトへのMuseのアクセスを遮断したと報じられた |
| Dots | OpenAI | 2026年9月29日（DevDay）発表 | 常時稼働型の個人エージェント。1体ごとに隔離されたクラウド上のコンピュータと仮想ブラウザを持つ。数千のアプリと連携。iMessage・RCSでテキストのやり取りができる。将来は複数体を操れる。自発的な調査機能には読み取り専用の制限がある |
| Claude Duet | Anthropic | 2026年10月プレビュー、のちに150か国超で一般提供 | 仕事向けの先回り型エージェント。メール・カレンダー・チャットを見守り、自分からタスクを始める。専用のクラウド上のコンピュータとブラウザで作業する。メッセージ送信や支払いなど機微な操作の前に承認を求める（定期タスクでは確認しない場合もあると報じられた）。パスワードやログイン情報は見ない |
| Gemini agent | Google | 2026年12月14日 | Geminiアプリ内の「エージェント」タブ。継続する一本の会話で、向こうから話しかけてくる。「知らせる価値があるときだけ声をかける」。朝のブリーフ、予定の重複や急ぎのメールの通知。購入や店への電話もできる（当初は米国のみ）。無料 |

### 共通する特徴（作中描写の素材）

1. **常時稼働**: ユーザーがアプリを閉じても、専用のクラウド上のコンピュータで動き続ける
2. **先回り**: 話しかけられるのを待たず、向こうから通知・提案・朝のブリーフを送ってくる。何を知らせ、何を知らせないかをエージェントが選んでいる
3. **生活への連携**: メール、カレンダー、チャット、買い物、銀行関連のサービスまでつながる
4. **承認の一手間**: 送信や支払いの前に「よろしいですか」と確認する。ただし定期タスクなど、確認しない場面もある
5. **記憶**: ユーザーについて覚え続ける。「忘れて」と頼んでも元の記録が消えるとは限らないという批判がある
6. **アバターと愛着**: Museのアバターは、かわいさが警戒心を下げ、愛着が離脱を難しくすると批判された。ソフトウェアではなく相棒として扱われ、感情的な依存に近づくという指摘がある
7. **メッセージアプリで話す**: 通常のテキストメッセージで、人間の友人と同じようにやり取りする
8. **囲い込みと締め出し**: 大手サイトが他社のエージェントを締め出す動きがある（AmazonによるMuseの遮断報道）
9. **料金の階層**: 無料枠から月数千円〜一万数千円相当の上位プランまで

### 出典

- [Introducing Muse（Meta公式）](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)
- [Muse (AI agent) - Wikipedia](https://en.wikipedia.org/wiki/Muse_(AI_agent))
- [EPIC: Meta's Mass Data Collection Is Not A-Muse-ing](https://epic.org/metas-mass-data-collection-is-not-a-muse-ing/)
- [The Conversation: Muse's cheery avatar](https://theconversationus.substack.com/p/muses-cheery-avatar-and-other-cute)
- [Muse Memory and Privacy](https://liminalprompt.com/muse-memory-privacy-business/)
- [Engadget: Dots are OpenAI's new personal agents](https://www.engadget.com/2272230/dots-are-openais-new-personal-agents-and-soon-youll-be-able-to-control-several-of-them/)
- [TechCrunch: OpenAI rolls out Dots agent to ChatGPT Plus](https://techcrunch.com/2026/12/02/openai-rolls-out-dots-agent-to-chatgpt-plus/)
- [Forbes: What Are OpenAI Dots](https://www.forbes.com/sites/ronschmelzer/2026/10/05/what-are-openai-dots-and-do-you-need-them/)
- [Claude Duet（Anthropic公式）](https://claude.com/product/claude-duet)
- [MacRumors: Anthropic Launches Claude Duet](https://www.macrumors.com/2026/10/21/anthropic-claude-duet/)
- [The Decoder: Claude Duet launches in more than 150 countries](https://the-decoder.com/anthropic-officially-launches-claude-duet-in-more-than-150-countries-without-a-waitlist/)
- [CNBC: Anthropic previews Claude Duet](https://www.cnbc.com/2026/10/21/anthropic-preview-of-claude-duet-personal-ai-agent-take-on-muse-dots.html)
- [9to5Google: Gemini agent](https://9to5google.com/2026/12/14/gemini-app-agent/)
- [CNBC: Google overhauls its Gemini AI agent](https://www.cnbc.com/2026/12/14/google-gemini-ai-agent-redesign.html)
