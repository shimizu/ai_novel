# ai_novel

1880年代英国を舞台に、若き医師アーサーとフローレンス・ナイチンゲールが難事件に挑む仮想歴史ミステリー制作Project。

## Project Structure

- `plan.md`: 企画書。作品の最上位方針。
- `task.md`: 小説制作タスクリスト。
- `AGENTS.md`: AIエージェント向け作業ルール。
- `project/`: 制作憲法、文体、正史、制約。
- `reference/`: 参照資料。既存資料はこの直下に保持し、追加整理は `raw/` と `notes/` を使う。
- `world/`: 年表、地理、医療、社会制度、交通・郵便。
- `characters/`: 主要人物、関係者、キャスト管理。
- `mystery/`: 真相、証拠、伏線、ミスリード、公平性チェック。
- `outline/`: あらすじ、章立て、シーンリスト。
- `manuscript/`: 本文草稿と統合稿。
- `review/`: 論理、考証、文体、ベータ読者向け確認。
- `prompts/`: 役割別AIエージェント用プロンプト。

## Workflow

1. `plan.md` と `project/canon.md` を確認する。
2. 必要な `reference/` と `world/` を確認する。
3. 本文を書く前に `mystery/` と `outline/` を更新する。
4. 本文は `manuscript/draft_01/` に章単位で書く。
5. 改稿時は `review/` のチェック結果を残す。
