# Phase Board

現在の制作フェーズと直近の Next Actions を管理する。ゲートのチェック状態は `project/design_gates.md` を唯一の正とする。

## Current Phase

エッセイ02: 題材の聞き取り（題材を対話で決める）

小説の設計ゲートは使わない。進め方は `shared/forms/essay.md` の四段階。

| 段階 | 内容 | 状態 |
|---|---|---|
| 1 | 題材を、対話で決める | 進行中（最初の問いを出した） |
| 2 | 冒頭の数百字を試しに書いて、声を確かめる（`essays/trial/`） | 未着手 |
| 3 | 本文を書く（`essays/02_題.md`） | 未着手 |
| 4 | 書き手が読んで、直す | 未着手 |

## Resume Notes

- シリーズ: なし。形式: エッセイ。番号は 02（01 は「街に座る」、`essay/01` ブランチ）
- ブランチ: 作業用の `claude/tender-galileo-md7t0o`（`main` から切ったもの）。`essay/02` への取り込み方は、作者が決める
- 読んだもの（2026-12-18）: 標準のファイル、`shared/forms/essay.md`、`shared/material/` の全部、見本の 01 と 04
- エッセイ01の題材のメモ（`essay/01` の `essays/01_machi_ni_suwaru_memo.md`）は、作者の許しを得て読んだ。原稿も、声の見本として読んだ（声の特徴は `project/style_guide.md`）。試し書きは読んでいない
- メモのうち、作者から聞いたことを `shared/material/` に移した（膨らませて足したことと、調べたことは移していない）。この変更は `main` にも入れる必要がある
- 題材は新しいものにする。文体はエッセイ01と揃える（作者の決定、2026-12-18）
- 文体は `project/style_guide.md` に、`shared/forms/essay.md` の「文体」を写してある

## Next Actions

- 作者の答えを受けて、題材を決める。聞いたことは `essays/02_題_memo.md` に、ほかの作品でも使えるものは `shared/material/` に書く
- 題材が決まったら、冒頭の数百字を `essays/trial/` に書いて、声を確かめる
- セッションを終える前に、このファイルと `project/design_snapshot.md` を更新し、プッシュする
