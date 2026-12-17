# AGENTS.md

このリポジトリは、AIエージェントを使って小説を構築するためのProjectである。`main` は新作用の初期状態で、作品は `novel/<作品名>` のブランチで作る。

## 最上位方針

- `plan.md` の企画を最上位方針とする。
- `project/workflow.md` の制作フローを必ず守る。
- `project/canon.md` に書かれた内容を決定済み設定として扱う。
- `project/design_gates.md` のチェックが完了するまで本文執筆に入らない。
- 設定を変更した場合は、本文だけでなく関連する `project/`、`world/`、`characters/`、`mystery/`、`outline/` を更新する。

## 作品ルール

- 作品固有のルールは `plan.md` と `project/canon.md` に従う（企画確定後に追記する）。
- ミステリーはフェアプレイを守る。解決篇に入る前に必要証拠を読者へ提示する。
- 史実と創作を混同しない。実在人物に架空犯罪を負わせない。
- 医療、性病、強制検査、女性差別などの題材は、刺激ではなく制度と人物の問題として扱う。

## 文体

- 基本の文体は `project/base_style.md`、見本は `reference/style_samples/`、作品ごとの決まりは `project/style_guide.md`。
- これまでの制作の教訓は `project/lessons.md`。新しい作品を始めるときに読む。

## 作業順

1. `plan.md`、`project/workflow.md`、`project/canon.md` を読む。
2. 現在の制作フェーズを `project/design_gates.md` で確認する。
3. 設計フェーズ中は `characters/`、`mystery/`、`world/`、`outline/` を更新する。
4. すべての設計ゲートが完了するまで、本文ファイル `manuscript/chNN.md` を新規作成しない。
5. 本文執筆後は `review/` の該当チェックを更新する。
6. 私小説は、聞き取りから始める（`project/workflow.md`「私小説の場合の読み替え」）。
7. セッションを終える前に、`project/phase_board.md` と `project/design_snapshot.md` を更新し、コミットしてプッシュする（`project/workflow.md`「セッションの切り方と申し送り」）。

## 推奨Skill

- 新しい作品を始める場合（「〇〇シリーズの新作を書く」「エッセイの新作を書く」など）は `.agent/skills/start-work/SKILL.md` を使う。
- 小説設計を対話で進める場合は `.agent/skills/novel-design-dialogue/SKILL.md` を使う。
- Codex、Claude、Geminiは各ツールのSkillプロキシ（`.codex/skills/`、`.claude/skills/`、`.gemini/skills/`）経由で参照する。それ以外のAIには `.agent/skills/novel-design-dialogue/SKILL.md` を直接渡す。

## ファイル運用

- `project/canon.md`: 決定済み設定のみを書く。
- `project/style_guide.md`: 文体、呼称、視点、表記を管理する。
- `mystery/truth.md`: 犯人、動機、真相など重大ネタバレを管理する。
- `mystery/evidence.md`: 証拠台帳を管理する。
- `outline/chapter_outline.md`: 章単位の構成を管理する。
- `manuscript/chNN.md`: 章単位の本文のみを置く。統合稿(compiled)は作らない。
- `shared/series/`: シリーズごとのパック（一覧は `shared/series/README.md`）。`shared/forms/`: 形式ごとの進め方。`shared/material/`: 私小説とエッセイの材料帳。どれも `main` で直す。

## 禁止事項

- `plan.md` の作品ルールに違反しない。
- 史実確認なしに実在人物の関係性、年齢、所在地を断定しない。
- 解決篇で初出の決定的証拠に頼らない。
- 大枠設計が未完了の状態で章本文の本執筆を始めない。例外は `project/design_gates.md` の Gate 2.5（試し書き）と Gate 2.7（序盤の先行執筆）が認める範囲に限る。
- 既存資料や本文を理由なく移動、削除、改名しない。
