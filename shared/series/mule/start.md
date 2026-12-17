# Muleシリーズ: 新作の始め方

2030年代後半の日本。4つのAIの派閥と、相棒AIが暮らしの背景にある世界。名前の理由は `world.md` の冒頭。

## 必ず読む

1. `shared/series/mule/world.md` — 共有の世界観
2. `shared/series/mule/works.md` — これまでの二作の要約と、次の作品が気をつけること

## 必要なら読む

作品のブランチにある。`git fetch origin <ブランチ>` のあと、`git show origin/<ブランチ>:<ファイル>` で読む。

| 知りたいこと | 場所 |
|---|---|
| 相棒AIの仕様の元の文書 | `novel/datacenter-hakai-keikaku` の `world/ai_agents.md` |
| 派閥と、利用者どうしの争い | `novel/datacenter-hakai-keikaku` の `world/factions.md` |
| 暮らしの細部（下請けの仕事、地方都市の一人暮らし） | `novel/datacenter-hakai-keikaku` の `world/daily_life.md` |
| charalio の仕組み | `novel/yami-baito-bot` の `world/charalio.md` |
| 各作品の決定済み設定 | 各ブランチの `project/canon.md` |
| 取材のメモ | 各ブランチの `reference/memo.md` |

## 読まないもの

- 前の二作の原稿（`manuscript/`）。声は作品ごとに決めるので、読まない。作者が読むように言ったときだけ読む

## シリーズの決まり

- 声は引き継がない。人称、視点、会話の表記は、作品ごとに Phase 2.5 で決める。基本の文体は `project/base_style.md`
- 人物は引き継がない。これまでの二作は、舞台の市も人物も別。前の作品の人物を出すなら、企画の段階で作者が決める
- 前の作品の事件に触れない。触れる作品を書くなら、企画の段階で作者が決める
- 4派閥の名前は英語で書く（Clove、Chatty、Germi、Mule）。実在の企業、製品、サービスの名前は出さない
- 西暦は特定しない。地名は出さない
- 世界に新しく足したことは、作品のブランチの `project/canon.md` に書く。次の作品でも前提にするものは、作品が一区切りついたときに `world.md` へ足す

## 企画で最初に決めること

- この世界の、どの場所の、誰の話か（これまでは、データセンターの下請けの作業員、AIのサービスの運営側のデータサイエンティスト）
- 4派閥と相棒AIは、背景か、話の中心か（これまでの二作は、どちらも背景）
- 前の二作との時間の前後関係（まだ決まっていない）
