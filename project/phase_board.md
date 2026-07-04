# Phase Board

現在の制作フェーズと直近の Next Actions を管理する。ゲートのチェック状態は `project/design_gates.md` を唯一の正とする。

## Current Phase

Phase 8: 改稿(各種レビュー反映済み、ユーザーの最終通読待ち)

## Resume Notes

次回再開時は `project/design_snapshot.md` を先に読む。人物弧、ハロウの位置づけ、完了済み設計をそこに集約している。改稿タスクの完了履歴は git のコミットログ(`fix:`/`docs:` プレフィックス)を正とする(`task.md` は改稿タスク完了に伴い削除済み)。

## Phase Status

| Phase | 内容 | 状態 |
|---|---|---|
| 1 | 企画の固定 | 完了 |
| 2 | キャラクター設計 | 完了 |
| 3 | 核となるミステリー設計 | 完了 |
| 4 | 世界観・考証設計 | 完了 |
| 5 | プロット設計 | 完了 |
| 6 | 執筆準備ゲート | 完了 |
| 7 | 本文執筆 | 完了(全12章・約67,900字の初稿) |
| 8 | 改稿 | review/ 全4チェック(logic / historical / style / beta_reader)の全章通し確認と、外部レビュー(claude / codex / gemini)の反映が完了。残るはユーザーの最終通読レビューのみ |

## Next Actions

- ユーザーによる通読レビューを受け、指摘があれば改めて改稿する。確認観点は `review/beta_reader_questions.md` の「実読者レビューで特に確認したい点」を参照。
- 各章を手直しする際は `outline/chapter_outline.md` と `outline/scene_list.md` で目的、証拠、伏線、引きを確認する。
- 原稿は `manuscript/chNN.md` の章単位のみで管理する。統合稿は作らない。
