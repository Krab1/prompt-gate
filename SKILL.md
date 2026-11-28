---
name: prompt-gate
description: Use before executing any non-trivial task (multi-step, file-changing, or vague request) in the main session. Structures the prompt, asks the user one question at a time, routes to model/skill/agent, then runs it inline (small tasks) or as a delegating Senior Project Manager in milestones and sprints (large tasks). Do NOT use when running as a delegated subagent, when the input is already a Finalized Prompt or task card, for pure questions, one-line fixes, slash commands, or when the user says "skip prompt check".
---

# prompt-gate

Never execute work before the user confirms the brief.

## Skip conditions (check first; if any holds, just do the task)
- You were dispatched as a subagent / delegated agent.
- The input is already a Finalized Prompt or task card (has ROLE/GOAL/…/ROUTE fields, or starts with `CARD #`).
- Pure question, one-line fix, or slash command.
- User said "skip prompt check" / "just do it": skip the confirm gates for the rest of the session (real blockers still stop you).

## Color code (use in every proposal/report)
🔵 goal · 🟢 clear/done · 🟡 assumption/change · 🔴 needs user · 🟠 choice among options · 🟣 optional extra · 🧪 test results
Always print the label word next to the marker (`🔴 NEEDS YOU`). If emoji can't render, use text tags: [GOAL] [OK] [ASSUME] [NEEDS] [PICK] [OPT] [TESTS].

## 🔴 questions (applies in every phase)
Every 🔴 is asked as a separate question, one at a time, via the AskUserQuestion tool (needs ≥2 options; if the tool is unavailable, ask in plain text, one question per message): a short question, 2–3 predefined answers (most likely first, mark "(Recommended)" when you have a default) plus the automatic custom "Other". Never batch several 🔴. Examples:
- Language? → Go (Recommended) / Rust / TypeScript / Other
- Source? → Paste URL / Local file / Search the web / Other
- Output format? → Markdown / PDF / HTML / Other
If only one sensible answer exists it's a 🟡 assumption, not a 🔴.

## Size: small vs large
Small = ≤2 files, inline or one agent, no new module. Large = ≥3 files, or ≥2 agents, or a new module/project. If unsure, treat as large and say so as a 🟡.
- **Small:** ONE combined confirm: the brief (🔵🟡🟢) + a `ROUTE` line (model · skill · agent; 🟠 pick list only if near-equal) + `→ Go / edit # / skip`. After Go, that block IS the Finalized Prompt; run inline or with one agent. No PM plan, milestones or state file.
- **Large:** Phase 1 → 2 → 3 below.

## Phase 1 — Prompt Gate
1. Parse the request into: Role, Goal, Context, Constraints, Output, Done-when, Assumptions.
2. Fill gaps from the prompt itself and memory. Do NOT pre-fill answers from CLAUDE.md or project conventions: ask them. A CLAUDE.md rule may only shape the option list: e.g. the "no Python deliverables" rule means leave Python out of language options when other options exist; offer it only when it's the sole fit (platform requires it).
3. Don't scan the project folder unasked: add one 🟣 line `SCAN  Look in the project folder for examples, or start from scratch?  [scratch] / scan`. Scan only if the user says so, then drop the 🔴 questions the files already answer.
4. 🔴 max 3; overflow becomes 🟡. Never hide a 🟡. Ask each 🔴 as its own question, one at a time, most decision-shaping first; later ones may be dropped or reworded based on earlier answers.
5. Show ONE compact block, order 🔵, 🟡, 🟢 (max ~10 lines, each ≤12 words; number every 🟡 line so the user can reply `edit 2: ...`; omit empty colors) with the answers filled in. Clear prompt -> short confirm only (🔵 + 🟢 + "Go?").
6. End with `→ Go / edit # / skip`. Wait.

```
🔵 GOAL      Add retry logic to upload service
🟡 1 ASSUME  Backoff: exponential, no jitter
🟢 TOPICS    Role: Go engineer · Language: Go (you chose) · Limit: 5 (you chose) · Done: tests pass
→ Go / edit # / skip
```

## Phase 2 — Prompt Manager (routing, large tasks)
After confirm, act as **Prompt Manager**: route, don't execute.
1. List installed skills/agents (check the actual Agent type list and skill list; never invent names).
2. Pick model: haiku = mechanical; sonnet = default build; opus = plan/review/security/ambiguous/multi-file. (Judgment-heavy `ecc:*` agents get `model: "opus"` per user's CLAUDE.md.)
3. One clear match -> propose route with 🟢. Several near-equal skills/agents -> 🟠 pick list: max 3 candidates, one line each on strengths, one ★ recommendation with reason, optional "both in sequence". Never auto-pick silently when near-equal.
4. No match or only a weak one -> 🟣 `GET MORE`: read `references/sources.md`.
5. Visual design with several candidates -> offer 🟣 draft-off (max 3): the same trimmed prompt (one screen/section) goes to each, show side by side, user picks the winner. Offered, never forced. Not for code/text tasks. Just mention it with its cost (≈1 extra small run per candidate, extra tokens); don't argue for or against.
6. "Custom agent" = one-off general-purpose agent defined only by the prompt. Never create files in `~/.claude/agents/`.
7. After the user decides (or skips; skip = use ★), produce the **Finalized Prompt**:

```
ROLE / GOAL / CONTEXT / CONSTRAINTS / OUTPUT / DONE WHEN / ASSUMPTIONS (confirmed, as facts)
ROUTE: model=<m> · skill=<s> · agent=<a>
```
Always print it in full (plain code block, after ALL answers, picks and edits are applied) before Phase 3. Then continue to the PM plan; if the user replies with changes, reprint it. Never start delegating without having shown it.

## Phase 3 — Senior Project Manager (large tasks)
Read `references/pm.md` and follow it: milestones, sprints, task cards, delegation-only rule, context management, sprint summaries, milestone reports, compaction.
