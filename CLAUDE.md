# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 応答言語

ユーザーへの返答は常に日本語で行う（コミットメッセージ・設計文書も日本語）。

## プロジェクト概要

コードベースではなく、日本語の小説の制作リポジトリ。現行作品は『データセンター破壊計画』。2030年代後半の日本の地方都市を舞台にした近未来SF・心理サスペンスで、ミステリーではない。孤独な設備保守作業員・野口悟嗣が、自律型AIエージェント「Chatty Bots」に生活を預けていき、勤め先であるMuleのデータセンターを破壊する。取り調べの額縁（三人称・刑事の久保寺寄り）に、悟嗣の一人称「私」の私小説風の本編を挟む。作品の概要は `plan.md` を正とする（この作品の保存ブランチは `novel/datacenter-hakai-keikaku`。前作の1882年英国・ナイチンゲール篇は `novel/nightingale` ブランチに保存。`main` は新作用の初期状態）。ビルド・テスト・Lintは存在しない。すべてMarkdownの設計文書と原稿。

## 作業開始時に読むファイル（この順で）

1. `plan.md` — 企画書。最上位方針
2. `project/workflow.md` — Phase 1〜8の制作フロー
3. `project/design_gates.md` — ゲートのチェック状態（唯一の正）
4. `project/phase_board.md` — 現在フェーズと Next Actions
5. `project/canon.md` — 決定済み設定のみを記録（迷い中の案は書かない）
6. 再開時は `project/design_snapshot.md` も読む。現在の残タスクは `project/phase_board.md` の Next Actions を正とする

## 設計ゲート制ワークフロー

本文は最後に書く。`project/design_gates.md` の全ゲートが完了するまで `manuscript/chNN.md` を新規作成しない。例外は2つ。Gate 2.5「声の試し書き」の短い試し書きは `manuscript/trial/` に置いてよい（本文には流用しない）。Gate 2.7「序と第1章の先行執筆」を満たせば `manuscript/ch00.md`（序）と `manuscript/ch01.md` だけは先に書いてよい。設計変更が起きたら、本文より先に設計ファイル（`project/`、`world/`、`characters/`、`mystery/`、`outline/`）を更新する。

Phase: 1 企画 → 2 人物 → 2.5 声の試し書き → 3 侵食の核 → 4 世界観・考証 → 5 プロット → 6 執筆準備ゲート → 7 本文執筆 → 8 改稿。本文執筆後は `review/` の該当チェック（logic / historical / style / beta_reader）を更新する。

## 作品ルール（違反禁止）

- この物語は明確であってはならない。主人公の行為に理由を求めすぎない。行為を説明しきる原因（因縁、トラウマ、逆恨みなど）を設定しない
- 作品固有の設定は `plan.md` と `project/canon.md` を正とする
- 本編の中心は生活描写。便利な道具だったChatty Botsに依存していく過程を、濃密なエピソードの積み重ねで描く
- AIのモデル名は英語表記（Clove、Chatty、Germi、Mule、Chatty Bots）。4派閥の戦争は背景にとどめる
- 本作はミステリーではなく心理サスペンス。`mystery/` は「侵食の設計」に読み替える（`project/workflow.md` Phase 3）
- 理由は書かないが、道筋は見せる。「壊す」という考えがどこから来たか、主人公が何に気づき、何を聞いたかは読者に示す。道筋を消すと、分からなさではなく唐突さになる
- 分からなさは、根拠を天秤にかけて作らない。行為を説明しきる理由を置かず、原因から行為への橋を誰の台詞にも地の文にも書かないことで作る。不安は主人公から始まり、Chattyは聞かれた原因を答えるだけにする
- 相棒AIは一度も「壊せ」と命令しない。ただし肯定するだけの存在にもしない（良い助言をし、反対もし、人との関わりも勧める）。侵食は主人公の側で起きる
- 皮肉や対称の仕掛けを増やさない。何にもつながらない生活の場面（雑音）を混ぜる
- 実在のAI企業・製品名を派閥名に使わない。データセンター破壊の手口を実行可能な手順として書かない
- 史実と創作を混同しない。実在人物に架空犯罪を負わせない。史実確認なしに実在人物の関係性・年齢・所在地を断定しない
- 医療被害・性病・強制検査・女性差別は刺激ではなく制度と人物の問題として扱う
- 本文の視点・人称・文体は `project/style_guide.md` に従う。見本は `manuscript/trial/` の3本（01 本編、02 額縁、03 Chattyが出る場面）。本編ではChattyの言葉だけをかぎ括弧に入れる
- 既存資料や本文を理由なく移動・削除・改名しない

## ディレクトリ構成と役割

- `project/` — 制作憲法。`canon.md`（決定済み設定）、`style_guide.md`（文体・呼称・視点）、`design_gates.md`、`phase_board.md`、`constraints.md`
- `characters/` — 人物設計。各人物に表の目的・裏の恐れ・秘密・事件上の機能を持たせる
- `mystery/` — 本作では侵食の設計。`truth.md`（真相。重大ネタバレ）、`evidence.md`（侵食の段階表）、`foreshadowing.md`（伏線表）、`red_herrings.md`（供述と事実のずれ）、`fair_play_check.md`（両義性チェック）
- `world/` — 考証。`daily_life.md`（主人公の生活）、`ai_agents.md`（相棒AIの仕様）、`factions.md`（4派閥）、`society.md`（社会・法的な扱い）、年表、地理
- `outline/` — `synopsis.md`、`chapter_outline.md`（章構成）、`life_episodes.md`（生活エピソード・バンク）、`scene_list.md`
- `manuscript/` — `chNN.md`（章稿）。章単位のみで管理し、統合稿（compiled.md）は作らない
- `review/` — 改稿時のチェック結果を残す
- `reference/` — 参照資料。`memo.md` に要約
- `prompts/` — 役割別エージェント用プロンプト（outline / prose / mystery / history / editor）

## AI Skill

対話で小説設計を進める場合は `novel-design-dialogue` skill を使う（実体は `.agent/skills/novel-design-dialogue/SKILL.md`、Claude用プロキシは `.claude/skills/novel-design-dialogue/SKILL.md`）。設計ゲート未完了の間は本文執筆を拒否し、設計対話を続けるファシリテーターとして動く。
