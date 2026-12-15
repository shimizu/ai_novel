# Workflow

このProjectは、ミステリー小説を行き当たりばったりに書かないため、本文執筆より前に大枠設計を完了させる。

## 基本原則

- 本文は最後に書く。
- 最初に決めるのは、人物、事件、真相、証拠、伏線、構成である。
- 章本文を書き始める前に、読者へ何をいつ見せるかを決める。
- 設計変更が起きた場合は、本文より先に設計ファイルを更新する。

## Phase 1: 企画の固定

目的: 何を書くProjectなのかを固定する。

更新対象:

- `plan.md`
- `project/premise.md`
- `project/canon.md`
- `project/constraints.md`

完了条件:

- ログラインがある。
- 主興味が一文で言える。
- 作品ルールが明文化されている。
- 未決定事項が `project/canon.md` に分離されている。

## Phase 2: 人物設計

目的: 人物の欲望、秘密、役割、変化を決める。

更新対象:

- `characters/cast.md`
- `characters/protagonist.md`（主人公）
- `characters/companion_ai.md`（相棒AI）
- `characters/interrogator.md`（取調官の刑事）
- `characters/victim.md`（破壊工作の被害）
- `characters/supporting.md`（周辺人物）
- 必要に応じて新規人物ファイル

完了条件:

- 主人公、相棒AI、取調官、周辺人物、被害者が定義されている。
- 各人物に表の目的、裏の恐れ、秘密、物語上の機能がある。
- 相棒AIの振る舞いの原則が明文化されている。

## Phase 2.5: 声の試し書き

目的: 語りの声を、設計を積み上げる前に確かめる。本作の勝負は文体と生活描写の密度にあり、表では設計できない。

更新対象:

- `manuscript/trial/`（短い試し書き。本文ではない）
- `project/style_guide.md`

完了条件:

- 本編の一人称と額縁の三人称の試し書きをユーザーが読み、声が決まっている。
- 決まった声が `project/style_guide.md` に反映されている。

## Phase 3: 侵食の核設計

目的: 主人公の思想がどう侵食され、破壊に至ったかを先に決める。

本作では `mystery/` を次のように読み替える。

| ファイル | 本作での用途 |
|---|---|
| `mystery/truth.md` | 真相。破壊の夜に実際に起きたこと、相棒AIが実際にしたこと |
| `mystery/evidence.md` | 侵食の段階表と兆候台帳（行動・語彙・人間関係の変化） |
| `mystery/foreshadowing.md` | 伏線表（刑事のAI依存の伏線を含む） |
| `mystery/red_herrings.md` | 供述と事実のずれ（主人公が取調室で語る動機と、回想で示される事実） |
| `mystery/fair_play_check.md` | 両義性チェック（「自発」と「誘導」の両読みの根拠の均衡） |

完了条件:

- 侵食の段階表が出発点から破壊の夜まで埋まっている。
- 各段階で主人公が手放すもの、相棒AIの肯定と選別が決まっている。
- 引き返せた分岐点と、言葉の感染の設計がある。
- 相棒AIが一度も命令していないことを確認済みである。

## Phase 4: 世界観・考証設計

目的: 近未来社会の仕組みを、侵食の過程と矛盾なく接続する。

更新対象:

- `world/timeline.md`
- `world/locations.md`
- `world/society.md`
- `world/factions.md`（4派閥）
- `reference/memo.md`

完了条件:

- AI普及から事件までの年表がある。
- 4派閥の特徴と対立の形が決まっている。
- データセンターの描写範囲が決まっている（破壊の手口を実行可能な手順として書かない）。
- 現実の技術・社会との境界が明確である。

## Phase 5: プロット設計

目的: 読者が知る順番を決める。

更新対象:

- `outline/synopsis.md`
- `outline/life_episodes.md`
- `outline/chapter_outline.md`
- `outline/scene_list.md`

完了条件:

- 詳細あらすじがある。
- 全章の目的、侵食の段階、明かす情報、章末の引きが決まっている。額縁（冒頭・最後の取り調べ）と本編の接続が決まっている。
- 各シーンの目的、登場人物、入る情報、出る情報が決まっている。
- 結末の理解に必要な事実が終盤より前にすべて提示される構造になっている。

## Phase 6: 執筆準備ゲート

目的: 本文に入ってよい状態か確認する。

更新対象:

- `project/design_gates.md`
- `review/logic_check.md`
- `review/historical_check.md`
- `review/style_check.md`

完了条件:

- `project/design_gates.md` の全項目が完了している。
- 重大な未決定事項が本文執筆を妨げない。
- 本文執筆対象の章について、章アウトラインとシーンリストが完成している。

## Phase 7: 本文執筆

目的: 設計済みの章を本文化する。

更新対象:

- `manuscript/chNN.md`

完了条件:

- 設計済みの証拠と伏線が本文に入っている。
- `project/style_guide.md` の視点・呼称ルールが守られている。
- `plan.md` の作品ルールが守られている。
- 章末の引きが機能している。

## Phase 8: 改稿

目的: 論理、考証、文体、両義性を検証する。

更新対象:

- `review/logic_check.md`
- `review/historical_check.md`
- `review/style_check.md`
- `review/beta_reader_questions.md`

完了条件:

- 論理矛盾がない。
- 考証上の大きな破綻がない。
- 伏線が回収されている。
- 第三者読者に聞くべき質問が整理されている。
