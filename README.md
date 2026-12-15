# ai_novel

現行作品: 『データセンター破壊計画』（2026-12-15 一旦完成。原稿は `manuscript/ch00.md`〜`ch13.md`、約55,700字）

AIエージェントを使ったミステリー小説制作Project。現在は新作の企画段階（作品の概要は `plan.md`）。この作品の保存ブランチは `novel/datacenter-hakai-keikaku`。前作（1882年英国・ナイチンゲール篇）は `novel/nightingale` ブランチに保存されている。`main` は新作用の初期状態。

## Project Structure

- `plan.md`: 企画書。作品の最上位方針。
- `AGENTS.md`: AIエージェント向け作業ルール。
- `project/`: 制作憲法、文体、正史、制約。
- `reference/`: 参照資料。
- `world/`: 年表、地理、医療、社会制度、交通・郵便。
- `characters/`: 主要人物、関係者、キャスト管理。
- `mystery/`: 真相と侵食の設計（段階表、伏線、供述と事実のずれ、両義性チェック）。
- `outline/`: あらすじ、章立て、シーンリスト。
- `manuscript/`: 本文草稿。章単位のみで管理し、統合稿は作らない。
- `review/`: 論理、考証、文体、ベータ読者向け確認。
- `prompts/`: 役割別AIエージェント用プロンプト。
- `.agent/skills/`: AIエージェント向けの共有Skill本体。
- `.claude/skills/`, `.codex/skills/`, `.gemini/skills/`: 各AIツール向けのSkillプロキシ。
- `.claude/commands/`: Claude系ツール向けのスラッシュコマンド。

## Workflow

このProjectは、ミステリー小説を行き当たりばったりに書かないため、設計ゲート制で進める。

1. `project/workflow.md` で制作フェーズを確認する。
2. `characters/` で主要人物と関係性を固める。
3. `mystery/` で侵食の核（段階表、真相、伏線、両義性）を固める。
4. `world/` で年代、地理、医療、社会制度の考証を固める。
5. `outline/` で全体プロット、章立て、シーンリストを固める。
6. `project/design_gates.md` の全ゲートを満たしてから `manuscript/` の本文執筆に入る。
7. 改稿時は `review/` のチェック結果を残す。

## AI Skill

対話しながら小説設計を固める場合は、`.agent/skills/novel-design-dialogue/SKILL.md` を使う。

Codex、Claude、Geminiでは、それぞれ `.codex/skills/novel-design-dialogue/SKILL.md`、`.claude/skills/novel-design-dialogue/SKILL.md`、`.gemini/skills/novel-design-dialogue/SKILL.md` のプロキシから共有Skillを参照する。その他のAIには `.agent/skills/novel-design-dialogue/SKILL.md` を直接渡す。
