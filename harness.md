# AI Novel Harness

> 注: 本文書は最初の作品（ミステリー）の制作時に書かれた。現在の制作フローには、声の試し書き（Phase 2.5）、序盤の先行執筆（Phase 2.7）、基本の文体（`project/base_style.md`）、制作の教訓（`project/lessons.md`）が加わっている。現行の正は `project/workflow.md` と `project/design_gates.md`。

この文書は、このプロジェクトで小説をAIに書かせるために構築されたハーネスの仕組みを、技術者向けに整理したものです。

ここでいうハーネスは、単一の実行プログラムではなく、Markdownファイル群、エージェント向け指示、設計ゲート、役割別プロンプト、SkillプロキシによってAIの入力、状態遷移、出力先、禁止事項を制御するファイルベースの制作基盤です。

## 1. 全体像

このプロジェクトは、AIに直接本文を書かせる前に、企画、人物、真相、証拠、伏線、考証、章構成を段階的に固定する設計になっています。

AIエージェントは以下の順に動作します。

1. 最上位方針を読む。
2. 現在フェーズと設計ゲートを確認する。
3. フェーズに応じた設計ファイルだけを更新する。
4. ゲート完了までは本文を書かない。
5. 本文執筆後はレビュー用チェックファイルを更新する。

中心となる制御ファイルは以下です。

| 種別 | ファイル | 役割 |
|---|---|---|
| 最上位方針 | `plan.md` | 作品コンセプト、ジャンル、主要人物、正体隠しなどの最上位仕様 |
| エージェント規約 | `AGENTS.md` | すべてのAIエージェント向け作業ルール |
| Claude向け規約 | `CLAUDE.md` | Claude Code向けの読み順、禁止事項、構成説明 |
| ワークフロー | `project/workflow.md` | Phase 1からPhase 8までの制作工程 |
| ゲート | `project/design_gates.md` | 本文執筆可否を決めるチェックリスト |
| 現在状態 | `project/phase_board.md` | 現在フェーズ、再開メモ、Next Actions |
| 決定済み設定 | `project/canon.md` | 確定済みの正史だけを置く状態ストア |
| 再開用要約 | `project/design_snapshot.md` | 長期作業再開時の要約キャッシュ |

## 2. ハーネスの設計思想

### 2.1 本文生成を最後に回す

ミステリー小説では、真相、証拠、伏線、ミスリード、解決順が未確定のまま本文を書くと、後段でフェアプレイが崩れます。

そのため `project/workflow.md` は、本文執筆を Phase 7 に置き、Phase 1からPhase 6で以下を先に固定します。

- 企画
- キャラクター
- 核となるミステリー
- 世界観と考証
- プロット
- 執筆準備ゲート

`project/design_gates.md` が完了するまで `manuscript/chNN.md` を新規作成しない、というルールが `AGENTS.md`、`CLAUDE.md`、Skill、本文担当プロンプトに重複して書かれています。

### 2.2 Canonを唯一の確定設定ストアにする

`project/canon.md` は「決定済み設定のみ」を記録します。案、候補、迷いは入れません。

AIは設計変更時に、本文だけでなく関連する以下の領域も更新する必要があります。

- `project/`
- `world/`
- `characters/`
- `mystery/`
- `outline/`

これにより、本文と設計資料の不整合を減らす構成になっています。

### 2.3 ゲートを状態機械として使う

`project/design_gates.md` は、本文執筆可否の状態機械として機能します。

現在は Gate 1 から Gate 7 まで完了しており、本文執筆可能な状態です。一方で、ハーネス上の一般ルールとしては、ゲート未完了時にAIが本文生成を求められた場合、本文を書かず、未完了ゲートを報告する動作になります。

### 2.4 AIごとの差をプロキシで吸収する

共有Skill本体は `.agent/skills/novel-design-dialogue/SKILL.md` にあります。

各AIツール向けには薄いプロキシを置き、同じ共有Skillへ誘導します。

| ツール | プロキシ |
|---|---|
| Codex | `.codex/skills/novel-design-dialogue/SKILL.md` |
| Claude | `.claude/skills/novel-design-dialogue/SKILL.md` |
| Gemini | `.gemini/skills/novel-design-dialogue/SKILL.md` |

各プロキシは共有Skillを読むよう指示し、設計ゲートが許可するまで本文を書かない制約を再掲します。

## 3. ディレクトリ構成

主要ディレクトリの責務は以下です。

| ディレクトリ | 責務 |
|---|---|
| `project/` | 制作憲法、正史、制約、文体、フェーズ、ゲート |
| `characters/` | 人物設計、役割、欲望、秘密、事件上の機能 |
| `mystery/` | 真相、証拠、伏線、ミスリード、フェアプレイ検査 |
| `world/` | 年代、地理、医療、社会制度、交通、郵便 |
| `outline/` | あらすじ、章立て、シーンリスト、プロット要件 |
| `manuscript/` | 章単位の本文草稿 |
| `review/` | 論理、考証、文体、ベータ読者向け確認 |
| `reference/` | 参照資料 |
| `prompts/` | 役割別AIエージェント用プロンプト |
| `.agent/skills/` | 共有Skill本体 |
| `.codex/skills/` | Codex向けSkillプロキシ |
| `.claude/skills/` | Claude向けSkillプロキシ |
| `.gemini/skills/` | Gemini向けSkillプロキシ |
| `.claude/commands/` | Claude向けスラッシュコマンド |

## 4. 制作フェーズ

`project/workflow.md` のPhase定義が、作業順序の正です。

| Phase | 内容 | 主な更新先 |
|---|---|---|
| 1 | 企画の固定 | `plan.md`, `project/premise.md`, `project/canon.md`, `project/constraints.md` |
| 2 | キャラクター設計 | `characters/` |
| 3 | 核となるミステリー設計 | `mystery/` |
| 4 | 世界観・考証設計 | `world/`, `reference/` |
| 5 | プロット設計 | `outline/` |
| 6 | 執筆準備ゲート | `project/design_gates.md`, `review/` |
| 7 | 本文執筆 | `manuscript/chNN.md` |
| 8 | 改稿 | `review/`, `manuscript/`, 必要に応じて設計ファイル |

`project/phase_board.md` による現在状態は Phase 8 です。全12章の初稿と主要レビュー反映は完了しており、残りはユーザーの最終通読レビュー待ちです。

## 5. 設計ゲート

`project/design_gates.md` は、以下のGateを持ちます。

| Gate | 内容 |
|---|---|
| Gate 1 | 企画 |
| Gate 2 | キャラクター |
| Gate 3 | 核となるミステリー |
| Gate 4 | 証拠と伏線 |
| Gate 5 | 世界観・考証 |
| Gate 6 | プロット |
| Gate 7 | 執筆開始判定 |

本文担当AIは、最低限以下を確認してから `manuscript/chNN.md` を作成します。

- Gate 1からGate 6が完了していること
- `Current Status` が本文執筆許可になっていること
- 対象章の章アウトラインとシーンリストが完成していること

この条件は `prompts/prose_agent.md` に明文化されています。

## 6. 役割別エージェント

`prompts/` には、特定の作業だけを担当するAI向けのプロンプトが置かれています。

### 6.1 Mystery Agent

ファイル: `prompts/mystery_agent.md`

責務:

- 真相、犯人、動機、証拠、伏線、ミスリードを設計する。
- 解決篇前に必要証拠が提示されるように管理する。
- 統計推理と現場観察の両方が必要な構造にする。

出力先:

- `mystery/truth.md`
- `mystery/evidence.md`
- `mystery/foreshadowing.md`
- `mystery/red_herrings.md`
- `mystery/fair_play_check.md`

### 6.2 History Agent

ファイル: `prompts/history_agent.md`

責務:

- 年代、地理、医学、郵便、鉄道、社会制度の整合を確認する。
- 史実と創作の境界を明確にする。
- 実在人物に架空犯罪を負わせないよう確認する。

出力先:

- `world/timeline.md`
- `world/locations.md`
- `world/medicine.md`
- `world/society.md`
- `world/transport_and_mail.md`
- `review/historical_check.md`

### 6.3 Outline Agent

ファイル: `prompts/outline_agent.md`

責務:

- 全体構成、章立て、シーン順を作る。
- 各章に問い、人物衝突、新証拠、章末の引きを入れる。
- 本文執筆前に全章の証拠提示順を確定する。

出力先:

- `outline/chapter_outline.md`
- `outline/scene_list.md`
- `outline/plot_requirements.md`

### 6.4 Prose Agent

ファイル: `prompts/prose_agent.md`

責務:

- `project/style_guide.md` の視点で本文を書く。
- 史実説明を場面、会話、証拠、記録に埋め込む。
- `plan.md` と `project/canon.md` の作品ルールを守る。

出力先:

- `manuscript/chNN.md`

### 6.5 Editor Agent

ファイル: `prompts/editor_agent.md`

責務:

- 視点ぶれ、説明過多、論理矛盾、考証ミス、伏線不足を指摘する。
- 修正対象を本文、設計ファイル、チェックリストに分ける。
- 重大なネタバレを扱う場合は `mystery/truth.md` と整合させる。

出力先:

- `review/logic_check.md`
- `review/historical_check.md`
- `review/style_check.md`

## 7. Skillベースの対話設計ハーネス

共有Skill `.agent/skills/novel-design-dialogue/SKILL.md` は、対話によって設計を進めるためのハーネスです。

### 7.1 起動条件

ユーザーが以下を求めた場合に使います。

- ミステリーまたはプロット駆動小説の設計
- 企画、人物、犯人、被害者、動機、手段、証拠、伏線、章構成の相談
- 設計ファイル更新
- ゲート完了前の本文執筆抑止

### 7.2 基本ループ

Skill本体は以下のループを定義しています。

1. `project/phase_board.md` から現在フェーズを特定する。
2. 次の意思決定を進めるため、1から3個の焦点化された質問をする。
3. 必要に応じて選択肢と推奨案を提示する。
4. ユーザー回答後、関連する設計ファイルを更新する。
5. 決定事項だけを `project/canon.md` に記録する。
6. `project/design_gates.md` と `project/phase_board.md` を更新する。
7. ゲート完了まで本文執筆に入らない。

### 7.3 参照ファイル

Skillは最初に以下を読むよう定義されています。

1. `plan.md`
2. `project/workflow.md`
3. `project/design_gates.md`
4. `project/phase_board.md`
5. `project/canon.md`

フェーズ別の編集対象は `.agent/skills/novel-design-dialogue/references/file-map.md` にまとめられています。

対話の質問順序は `.agent/skills/novel-design-dialogue/references/interview-flow.md` にまとめられています。

## 8. データフロー

### 8.1 設計時

```text
User request
  -> AGENTS.md / CLAUDE.md / Skill proxy
  -> shared Skill
  -> phase_board.md で現在フェーズ判定
  -> workflow.md / design_gates.md で許可作業判定
  -> phase-specific files を読む
  -> ユーザーへ質問
  -> 設計ファイル更新
  -> canon.md / design_gates.md / phase_board.md 更新
```

### 8.2 本文執筆時

```text
User asks for chapter draft
  -> prose_agent.md の参照順に読む
  -> design_gates.md で執筆可否を確認
  -> chapter_outline.md / scene_list.md で対象章の目的を確認
  -> evidence.md / foreshadowing.md で入れる証拠と伏線を確認
  -> style_guide.md / canon.md の制約を適用
  -> manuscript/chNN.md を作成または更新
```

### 8.3 改稿時

```text
User asks for revision or review
  -> editor_agent.md の参照順に読む
  -> manuscript/ を確認
  -> fair_play_check.md / review/*.md と照合
  -> 必要に応じて本文と設計ファイルを同期更新
  -> review/ の該当チェックを更新
```

## 9. 重要な不変条件

このハーネスがAIに守らせる不変条件は以下です。

| 不変条件 | 実装箇所 |
|---|---|
| 作品固有ルール（視点・正体隠し等）を守る | `plan.md`, `CLAUDE.md`, `project/canon.md`, `prompts/prose_agent.md` |
| 実在人物に架空犯罪を負わせない | `AGENTS.md`, `CLAUDE.md`, `project/canon.md`, `prompts/history_agent.md` |
| 解決篇で初出の決定的証拠に頼らない | `AGENTS.md`, `project/design_gates.md`, `mystery/fair_play_check.md` |
| 設計ゲート完了まで本文を書かない | `AGENTS.md`, `CLAUDE.md`, Skill, `prompts/prose_agent.md` |
| 本文は章単位で管理する | `AGENTS.md`, `README.md`, `manuscript/README.md` |
| 統合稿を作らない | `AGENTS.md`, `README.md`, `project/phase_board.md` |

## 10. 再開手順

AIが作業を再開する場合の推奨手順は以下です。

1. `plan.md` を読む。
2. `project/workflow.md` を読む。
3. `project/design_gates.md` を読む。
4. `project/phase_board.md` を読む。
5. `project/canon.md` を読む。
6. 再開時は `project/design_snapshot.md` も読む。
7. 現在フェーズに応じて必要な `characters/`, `mystery/`, `world/`, `outline/`, `manuscript/`, `review/` を読む。

`CLAUDE.md` では、現在の残タスクは `project/phase_board.md` の Next Actions を正とし、ゲートのチェック状態は `project/design_gates.md` を唯一の正とする、と定義されています。

## 11. Claude固有の接続

Claude向けには以下があります。

| ファイル | 役割 |
|---|---|
| `CLAUDE.md` | Claude Codeが作業開始時に読むプロジェクト規約 |
| `.claude/skills/novel-design-dialogue/SKILL.md` | 共有Skillへのプロキシ |
| `.claude/commands/novel-design-dialogue.md` | 対話型設計を開始するスラッシュコマンド |
| `.claude/settings.local.json` | 許可済みBash操作 |

`.claude/commands/novel-design-dialogue.md` は、共有Skillに従い、設計ゲートと現在フェーズを読んでから1から3個の質問をする、という起動ショートカットです。

`.claude/settings.local.json` では、`git add`、`git commit`、`git push` が許可対象として設定されています。

## 12. ファイル更新ルール

設計変更時は、単一ファイルだけを直すのではなく、関連する台帳を同期させます。

例:

- 真相を変えた場合:
  - `mystery/truth.md`
  - `mystery/evidence.md`
  - `mystery/foreshadowing.md`
  - `mystery/fair_play_check.md`
  - `outline/chapter_outline.md`
  - `outline/scene_list.md`
  - `project/canon.md`

- 人物設定を変えた場合:
  - `characters/*.md`
  - `project/canon.md`
  - `mystery/*.md`
  - `outline/*.md`

- 考証設定を変えた場合:
  - `world/*.md`
  - `reference/memo.md`
  - `review/historical_check.md`
  - 必要に応じて本文

この同期ルールにより、AIが局所的な本文修正だけで設定矛盾を残すリスクを抑えています。

## 13. 現在の運用状態

現在のプロジェクト状態は以下です。

- `project/design_gates.md`: Gate 1からGate 7まで完了。
- `project/phase_board.md`: Phase 8、改稿作業はレビュー反映済みで、ユーザー最終通読待ち。
- `manuscript/`: `ch01.md` から `ch12.md` まで存在。
- `review/`: logic / historical / style / beta_reader のチェックファイルが存在。

したがって、現時点のAI作業は主に以下になります。

- 最終通読レビューへの対応
- 章単位の改稿
- `review/` チェックの更新
- 改稿に伴う設計ファイルとの同期

## 14. 拡張ポイント

### 14.1 新しいAIツールを追加する場合

新しいAIツールを追加する場合は、既存のプロキシ方式に合わせます。

1. ツール固有のSkillディレクトリを作る。
2. その中に `novel-design-dialogue/SKILL.md` を置く。
3. 内容は共有Skill `.agent/skills/novel-design-dialogue/SKILL.md` へのプロキシにする。
4. 「設計ゲートが許可するまで本文を書かない」制約を再掲する。

### 14.2 新しい役割別エージェントを追加する場合

`prompts/` に新しいプロンプトを追加します。

推奨フォーマット:

```markdown
# <Role> Agent Prompt

あなたは<役割>担当のAIエージェントです。

## 参照順

1. ...

## 目的

- ...

## 出力先

- ...
```

既存の `Mystery Agent`、`History Agent`、`Outline Agent`、`Prose Agent`、`Editor Agent` と同様に、参照順、目的、出力先を固定するのが重要です。

### 14.3 機械的検証を追加する場合

現在のハーネスは主にMarkdown運用です。将来的に検証スクリプトを追加するなら、以下を自動チェック対象にできます。

- `project/design_gates.md` の未完了項目がある状態で `manuscript/chNN.md` が新規作成されていないか。
- 本文のどこにも `Arthur Conan Doyle` や姓が出ていないか(氏名は最後まで明示しない方式)。
- `manuscript/` に `compiled.md` のような統合稿が作られていないか。
- `mystery/evidence.md` の証拠が解決篇前に出ているか。
- 実在人物名が架空犯罪の犯人として記述されていないか。

## 15. 制約と注意点

このハーネスはAIの読み順と編集方針を強く誘導しますが、ランタイムで強制するプログラムではありません。

そのため、実際の安全性は以下に依存します。

- AIエージェントが `AGENTS.md` やSkillを読むこと。
- 作業開始時に `project/design_gates.md` と `project/phase_board.md` を確認すること。
- 変更時に関連ファイルを同期すること。
- レビュー時に `review/` と `mystery/fair_play_check.md` を更新すること。

現状は、複数AIツールが同じ共有Skillと同じMarkdown状態ストアを参照することで、一貫した制作運用を実現する設計です。
