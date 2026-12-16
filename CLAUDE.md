# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 応答言語

ユーザーへの返答は常に日本語で行う（コミットメッセージ・設計文書も日本語）。

## プロジェクト概要

コードベースではなく、日本語の小説の制作リポジトリ。`main` ブランチは、新しい作品を始めるための初期状態（空の設計テンプレート、基本の文体、制作の進め方）。ビルド・テスト・Lintは存在しない。すべてMarkdownの設計文書と原稿。

これまでの作品は、作品ごとのブランチに保存してある。

| ブランチ | 作品 |
|---|---|
| `novel/datacenter-hakai-keikaku` | 『データセンター破壊計画』。近未来SF・心理サスペンス。基本の文体はこの作品で決まった |
| `novel/nightingale` | 1882年英国を舞台にした仮想歴史ミステリー（ナイチンゲール篇） |

新しい作品は、`main` から `novel/<作品名>` のブランチを切って始める。`main` には作品の中身を入れない。

## 作業開始時に読むファイル（この順で）

1. `plan.md` — 企画書。最上位方針
2. `project/workflow.md` — 制作フロー
3. `project/design_gates.md` — ゲートのチェック状態（唯一の正）
4. `project/phase_board.md` — 現在フェーズと Next Actions
5. `project/canon.md` — 決定済み設定のみを記録（迷い中の案は書かない）
6. `project/base_style.md` — 基本の文体。見本は `reference/style_samples/`
7. `project/lessons.md` — これまでの制作の教訓
8. 再開時は `project/design_snapshot.md` も読む

## 設計ゲート制ワークフロー

本文は最後に書く。`project/design_gates.md` の全ゲートが完了するまで `manuscript/chNN.md` を新規作成しない。例外は2つ。Gate 2.5「声の試し書き」の短い試し書きは `manuscript/trial/` に置いてよい。Gate 2.7「序盤の先行執筆」を満たせば、序章（`manuscript/ch00.md`）と第1章（`manuscript/ch01.md`）だけは先に書いてよい。設計変更が起きたら、本文より先に設計ファイルを更新する。

Phase: 1 企画 → 2 人物 → 2.5 声の試し書き → 2.7 序盤の先行執筆 → 3 物語の核 → 4 世界観・考証 → 5 プロット → 6 執筆準備ゲート → 7 本文執筆 → 8 改稿。本文執筆後は `review/` の該当チェックを更新する。

設計は対話で進める。1〜3個の問いと、選択肢と、おすすめを出す。決めるのはユーザー。

## 文体

- 基本の文体は `project/base_style.md` に従う。作品ごとの決まりは `project/style_guide.md`
- 書く前に、`reference/style_samples/` の見本を読む
- ユーザーから文体の指摘を受けたら、その場で直し、同じ間違いを繰り返さないよう `project/style_guide.md` に規則として書く

## このブランチの作品: 『闇バイトBOT』

このブランチ（`novel/yami-baito-bot`）は、『闇バイトBOT』の制作ブランチ。2026-12-16 に一旦完成（序と十章、約3万8千字）。

- 『データセンター破壊計画』と同じ世界（2030年代後半）の近未来SF。舞台は北関東の地方都市（名前は出さない）
- 主人公は、AIキャラクターチャットサービス charalio と契約して在宅で働くデータサイエンティスト。charalio は、利用者の人となりを四つのスコアで測り、選んだ若者を求人サイトへ送っている
- 最重要原則: 主人公は一度も悪いことをしない。画面の数字を良くするだけである
- 語り: 主人公の一人称「私」。かぎ括弧に入れるのは、合成音声で届く同僚の言葉だけ。序章は事典のような地の文。第10章は主人公の説明で、会話文を置かない
- 章の題は、データサイエンスの用語でそろえる（偽陽性、対照群、類似度、再学習、ドリフト、リテンション、欠損値、名寄せ、帰無仮説、オーケストレーション）
- 主人公は「闇バイト」と言わない。その言葉を言うのはニュースだけ
- 仕組みの形は具体的に書く。犯罪そのもののやり方、捜査や規制の逃れ方、実在のサービスの制限の外し方は書かない
- 決めないこと: 担任の事件が主人公の仕事の一件なのか。同僚が人間なのか
- 設定の正は `plan.md` と `project/canon.md`。文体の決まりは `project/style_guide.md`。仕組みの詳細は `world/charalio.md`

## 共通ルール

- 作品固有の設定とルールは `plan.md` と `project/canon.md` を正とする。企画が固まったら、このファイルに要約を追記する
- 人物の行為に、説明しきる理由を与えすぎない。ただし、行為に至る道筋は見せる
- 設計上の決まりを、登場人物の頭や口を借りて念押ししない
- 実在の人物・企業・製品に、架空の犯罪や加害を負わせない。連想させる名前を使う場合も、性格や振る舞いは実在のものをなぞらない
- 危険な行為（破壊、犯罪の手口など）を、実行可能な手順として書かない
- 事実確認なしに、実在の人物・制度・現場のことを断定しない。確かめられなかったことは、未確認として `review/historical_check.md` に残す
- センシティブな題材は、刺激ではなく、制度と人物の問題として扱う
- 既存資料や本文を、理由なく移動・削除・改名しない

## ディレクトリ構成と役割

- `project/` — 制作の決まり。`canon.md`（決定済み設定）、`base_style.md`（基本の文体）、`style_guide.md`（作品ごとの文体）、`workflow.md`、`design_gates.md`、`phase_board.md`、`lessons.md`（教訓）、`constraints.md`
- `characters/` — 人物設計
- `mystery/` — 物語の核。ミステリーなら `truth.md`（真相）、`evidence.md`（証拠台帳）、`foreshadowing.md`（伏線表）、`red_herrings.md`、`fair_play_check.md`。ほかのジャンルでは、作品に合わせて読み替える（`project/workflow.md` Phase 3）
- `world/` — 考証。年表、地理、社会制度（テーマに応じて追加）
- `outline/` — `synopsis.md`、`chapter_outline.md`（章構成）、`scene_list.md`
- `manuscript/` — `chNN.md`（章稿）。章単位のみで管理し、統合稿は作らない。`trial/` は試し書き
- `review/` — チェックの結果を残す
- `reference/` — 参照資料。`memo.md` に取材の要約、`style_samples/` に文体の見本
- `prompts/` — 役割別エージェント用プロンプト

## AI Skill

対話で小説設計を進める場合は `novel-design-dialogue` skill を使う（実体は `.agent/skills/novel-design-dialogue/SKILL.md`、Claude用プロキシは `.claude/skills/novel-design-dialogue/SKILL.md`）。設計ゲート未完了の間は、ゲートが認める範囲を除いて本文執筆を拒否し、設計対話を続ける。
