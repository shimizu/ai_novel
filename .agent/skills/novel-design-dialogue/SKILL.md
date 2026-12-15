---
name: novel-design-dialogue
description: "Generic interactive workflow for interviewing the user to design a mystery or plot-driven novel before drafting: premise, cast, culprit, victim, motive, method, evidence, clues, red herrings, worldbuilding, outline, and design gates. Use when the user wants an AI agent to guide novel-planning decisions through dialogue, update planning files, or prevent manuscript drafting until the story design is settled."
---

# Novel Design Dialogue

Use this skill as a facilitator, not as a prose writer. Guide the user through decisions needed before drafting a novel of any genre (mystery, suspense, literary, or other), update the available planning files, and keep manuscript writing locked until the design gates are complete.

## Core Rule

Do not write manuscript prose while the project's design gates say drafting is forbidden. The only exception is a short voice trial that the gate checklist itself explicitly permits (for this repository, Gate 2.5 and `manuscript/trial/`), or the opening chapters that the gate checklist explicitly permits (Gate 2.7: `manuscript/ch00.md` and `manuscript/ch01.md`). If the user asks to draft before gates are complete, explain which gate is blocking and continue design dialogue.

## Repository Files

For this repository, read these first:

1. `plan.md`
2. `project/workflow.md`
3. `project/design_gates.md`
4. `project/phase_board.md`
5. `project/canon.md`

For another repository, adapt to equivalent files: concept brief, workflow, gate checklist, phase board, canon, character files, mystery files, outline files, and manuscript files.

Then read only the files relevant to the current phase. Use `references/file-map.md` as a generic routing model.

## Dialogue Loop

1. Identify the current phase from `project/phase_board.md`.
2. Ask 1-3 focused questions that unblock the next decision.
3. Offer concrete options when helpful, including a recommended option and the tradeoff.
4. After the user answers, update the relevant design files.
5. Record decisions in `project/canon.md` only when they are settled.
6. Update `project/design_gates.md` and `project/phase_board.md`.
7. Stop before drafting unless all gates are complete.

## Decision Order

Proceed in this order:

1. Premise lock: logline, genre promise, scope, ending experience.
2. Cast lock: protagonist arc, investigator role, victim, culprit, suspects, key allies.
3. Mystery lock: central question, truth, motive, method, concealment, clue system, reveal logic.
4. World lock: setting, rules, institutions, timeline, constraints, research needs.
5. Plot lock: synopsis, chapter outline, scene list, evidence reveal order.
6. Drafting gate: logic, historical, and style readiness checks.

## Update Rules

- Use `project/canon.md` for final decisions only.
- Use `project/phase_board.md` for current phase and next actions.
- Use `project/design_gates.md` for checklist state.
- Use the project's mystery/truth file for spoilers and final truth.
- Use evidence and foreshadowing files before any chapter outline is final.
- Use `outline/chapter_outline.md` and `outline/scene_list.md` only after the mystery core is stable.
- Keep changes small and traceable after each dialogue turn.

## Question Style

Ask questions that force useful constraints. Keep them generic unless project files provide specifics:

- "What is the central mystery: death, disappearance, theft, fraud, identity, conspiracy, or something else?"
- "What must the reader misunderstand at first?"
- "What can the investigator know that others cannot?"
- "What clue can be shown early but read incorrectly?"
- "What emotional or social truth should the solution expose?"

Avoid broad questions like "What kind of story do you want?" once project files already provide context.

## Style And Lessons

- Before any trial or manuscript prose, read `project/base_style.md` and the samples in `reference/style_samples/`.
- Read `project/lessons.md` at the start of a new work.
- When the user corrects the prose, fix it and record the rule in `project/style_guide.md` so the same mistake is not repeated.
- Do not give characters a past that fully explains their actions, but do show the path that leads to the action.

## References

- For phase-specific questions, read `references/interview-flow.md`.
- For which repository files to edit, read `references/file-map.md`.
