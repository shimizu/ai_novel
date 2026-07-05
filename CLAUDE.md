# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

コードベースではなく、日本語の仮想歴史ミステリー小説の制作リポジトリ。1880年代英国（1882年）を舞台に、若き医師アーサー（後のアーサー・コナン・ドイル。氏名は本文では最後まで明かさない）と、病床の安楽椅子探偵フローレンス・ナイチンゲールが事件に挑む。ビルド・テスト・Lintは存在しない。すべてMarkdownの設計文書と原稿。

## 作業開始時に読むファイル（この順で）

1. `plan.md` — 企画書。最上位方針
2. `project/workflow.md` — Phase 1〜8の制作フロー
3. `project/design_gates.md` — ゲートのチェック状態（唯一の正）
4. `project/phase_board.md` — 現在フェーズと Next Actions
5. `project/canon.md` — 決定済み設定のみを記録（迷い中の案は書かない）
6. 再開時は `project/design_snapshot.md` も読む。現在の残タスクは `project/phase_board.md` の Next Actions を正とする（`task.md` は改稿タスク完了に伴い削除済み）

## 設計ゲート制ワークフロー

本文は最後に書く。`project/design_gates.md` の全ゲートが完了するまで `manuscript/chNN.md` を新規作成しない。設計変更が起きたら、本文より先に設計ファイル（`project/`、`world/`、`characters/`、`mystery/`、`outline/`）を更新する。

Phase: 1 企画 → 2 キャラクター → 3 ミステリー核 → 4 世界観・考証 → 5 プロット → 6 執筆準備ゲート → 7 本文執筆 → 8 改稿。本文執筆後は `review/` の該当チェック（logic / historical / style / beta_reader）を更新する。

## 作品ルール（違反禁止）

- 主人公は全編を通して「アーサー」とだけ呼び、姓・フルネームを一切出さない。氏名は最後まで明示せず、正体は最終章の着想場面（動かぬ兄と歩く弟の探偵、医者の語り手）と、本書冒頭の一行を書き始める循環構造で読者にだけ示す
- ナイチンゲールは現場に出ない。病室から書簡・統計・資料・面会のみで推理する。内面は直接描写せず、言葉・沈黙・書簡で示す
- フェアプレイ厳守。解決篇より前に必要証拠をすべて読者に提示する。解決篇で初出の決定的証拠に頼らない
- ミスリードは事実の隠蔽ではなく解釈の誘導で作る
- 史実と創作を混同しない。実在人物に架空犯罪を負わせない。史実確認なしに実在人物の関係性・年齢・所在地を断定しない
- 医療被害・性病・強制検査・女性差別は刺激ではなく制度と人物の問題として扱う
- 本文はアーサーの一人称。彼が見聞き・読み・推測したことだけを書く
- 既存資料や本文を理由なく移動・削除・改名しない

## ディレクトリ構成と役割

- `project/` — 制作憲法。`canon.md`（決定済み設定）、`style_guide.md`（文体・呼称・視点）、`design_gates.md`、`phase_board.md`、`constraints.md`
- `characters/` — 人物設計。各人物に表の目的・裏の恐れ・秘密・事件上の機能を持たせる
- `mystery/` — `truth.md`（犯人・動機・真相。重大ネタバレ）、`evidence.md`（証拠台帳）、`foreshadowing.md`（伏線表）、`red_herrings.md`、`fair_play_check.md`
- `world/` — 考証。年表、地理、医療、社会制度、交通・郵便
- `outline/` — `synopsis.md`、`chapter_outline.md`（章構成）、`scene_list.md`
- `manuscript/` — `chNN.md`（章稿）。章単位のみで管理し、統合稿（compiled.md）は作らない
- `review/` — 改稿時のチェック結果を残す
- `reference/` — 参照資料。`memo.md` に統合済み
- `prompts/` — 役割別エージェント用プロンプト（outline / prose / mystery / history / editor）

## AI Skill

対話で小説設計を進める場合は `novel-design-dialogue` skill を使う（実体は `.agent/skills/novel-design-dialogue/SKILL.md`、Claude用プロキシは `.claude/skills/novel-design-dialogue/SKILL.md`）。設計ゲート未完了の間は本文執筆を拒否し、設計対話を続けるファシリテーターとして動く。
