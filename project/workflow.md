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

## Phase 2: キャラクター設計

目的: 人物の欲望、秘密、役割、変化を決める。

更新対象:

- `characters/cast.md`
- `characters/protagonist.md`
- `characters/detective.md`
- `characters/victim.md`
- `characters/culprit.md`
- `characters/suspects.md`
- 必要に応じて新規人物ファイル

完了条件:

- 主人公、探偵役、接続役、被害者、犯人、主要容疑者が定義されている。
- 各人物に表の目的、裏の恐れ、秘密、事件上の機能がある。
- 実在人物と架空人物の境界が明確である。
- 実在人物に架空犯罪を負わせていない。

## Phase 3: 核となるミステリー設計

目的: 事件の真相を先に決める。

更新対象:

- `mystery/truth.md`
- `mystery/evidence.md`
- `mystery/foreshadowing.md`
- `mystery/red_herrings.md`
- `mystery/fair_play_check.md`

完了条件:

- 中核事件、犯人、被害者、動機、犯行手段、隠蔽方法が決まっている。
- 探偵役が見抜く鍵となる手がかりが決まっている。
- 視点人物が現場で拾う証拠が決まっている。
- フーダニット、ハウダニット、ホワイダニットの焦点移動が決まっている。
- 証拠台帳と伏線表が章単位で埋まっている。

## Phase 4: 世界観・考証設計

目的: 史実、地理、技術、社会制度を事件と矛盾なく接続する。

更新対象:

- `world/timeline.md`
- `world/locations.md`
- `world/society.md`
- 必要に応じて `world/` に専用ファイル
- `reference/memo.md`

完了条件:

- 作中年代が固定されている。
- 主要人物の年齢、所在地、活動時期が確認されている。
- 事件に関わる交通・通信・技術の使い方が決まっている。
- 専門用語と制度説明の扱いが決まっている。

## Phase 5: プロット設計

目的: 読者が知る順番を決める。

更新対象:

- `outline/synopsis.md`
- `outline/chapter_outline.md`
- `outline/scene_list.md`

完了条件:

- 詳細あらすじがある。
- 全章の目的、主な舞台、新しい問い、新証拠、ミスリード、章末の引きが決まっている。
- 各シーンの目的、登場人物、入る情報、出る情報が決まっている。
- 解決篇前に必要証拠がすべて提示される構造になっている。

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

目的: 論理、考証、文体、フェアプレイを検証する。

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
