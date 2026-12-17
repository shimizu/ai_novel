# ai_novel

AIエージェントを使った小説制作Project。`main` ブランチは、新しい作品を始めるための初期状態（空の設計テンプレート、基本の文体、制作の進め方）。

## 作品

作品は、作品ごとのブランチにある。

| ブランチ | 作品 |
|---|---|
| `novel/datacenter-hakai-keikaku` | 『データセンター破壊計画』（近未来SF・心理サスペンス、約5万6千字） |
| `novel/nightingale` | 1882年英国を舞台にした仮想歴史ミステリー（ナイチンゲール篇） |
| `novel/yami-baito-bot` | 『闇バイトBOT』（『データセンター破壊計画』と同じ世界の近未来SF、約3万8千字） |

『データセンター破壊計画』と『闇バイトBOT』は、同じ世界を舞台にした「Muleシリーズ」。`novel/nightingale` は「ナイチンゲールシリーズ」の第一作。シリーズごとの共有の設定は `shared/series/` にある。

新しい作品は、`main` から `novel/<作品名>` のブランチを切って始める。作品をまたいで使う世界観と材料帳は、`main` の `shared/` にある。

## 文体

- `project/base_style.md`: 作品をまたいで使う、基本の文体。
- `reference/style_samples/`: 文体の見本。
- `project/lessons.md`: これまでの制作の教訓。

## Project Structure

- `plan.md`: 企画書。作品の最上位方針。
- `AGENTS.md`: AIエージェント向け作業ルール。
- `project/`: 制作憲法、文体、正史、制約。
- `reference/`: 参照資料。
- `world/`: 年表、地理、医療、社会制度、交通・郵便。
- `characters/`: 主要人物、関係者、キャスト管理。
- `mystery/`: 真相、証拠、伏線、ミスリード、公平性チェック。
- `outline/`: あらすじ、章立て、シーンリスト。
- `manuscript/`: 本文草稿。章単位のみで管理し、統合稿は作らない。
- `review/`: 論理、考証、文体、ベータ読者向け確認。
- `prompts/`: 役割別AIエージェント用プロンプト。
- `shared/`: 作品をまたいで使うもの。シリーズごとのパック（`series/`）、形式ごとの進め方（`forms/`）、私小説・エッセイの材料帳（`material/`）。
- `.agent/skills/`: AIエージェント向けの共有Skill本体。
- `.claude/skills/`, `.codex/skills/`, `.gemini/skills/`: 各AIツール向けのSkillプロキシ。
- `.claude/commands/`: Claude系ツール向けのスラッシュコマンド。

## Workflow

このProjectは、ミステリー小説を行き当たりばったりに書かないため、設計ゲート制で進める。

1. `project/workflow.md` で制作フェーズを確認する。
2. `characters/` で主要人物と関係性を固める。
3. `mystery/` で核となる事件、真相、証拠、伏線、ミスリードを固める。
4. `world/` で年代、地理、医療、社会制度の考証を固める。
5. `outline/` で全体プロット、章立て、シーンリストを固める。
6. `project/design_gates.md` の全ゲートを満たしてから `manuscript/` の本文執筆に入る。
7. 改稿時は `review/` のチェック結果を残す。

## AI Skill

新しい作品を始めるときは、`.agent/skills/start-work/SKILL.md` を使う。「Muleシリーズの新作を書く」「エッセイの新作を書くよ」のように言うと、シリーズと形式に合わせて、`shared/` から要る文脈を読みこむ。

対話しながら小説設計を固める場合は、`.agent/skills/novel-design-dialogue/SKILL.md` を使う。

Codex、Claude、Geminiでは、それぞれ `.codex/skills/novel-design-dialogue/SKILL.md`、`.claude/skills/novel-design-dialogue/SKILL.md`、`.gemini/skills/novel-design-dialogue/SKILL.md` のプロキシから共有Skillを参照する。その他のAIには `.agent/skills/novel-design-dialogue/SKILL.md` を直接渡す。
