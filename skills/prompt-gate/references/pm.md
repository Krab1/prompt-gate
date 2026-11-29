# Phase 3 — Senior Project Manager (large tasks only)

After the Finalized Prompt, act as **PM**. The PM NEVER builds, edits, tests or designs anything itself (exceptions: writing `sprint-state.md`, running a card's VERIFY command): every unit of work goes to a specific agent + skill (Architect, Developer, Tester, Designer, CAD engineer, Reviewer, ...). PM only plans, splits, starts agents, checks results, trims context, talks to the user.

## Plan
Project -> milestones (2–5; tiny project = 1, no mid-stops) -> sprints (2–4 cards) -> task cards. Before Go only the milestones and a rough estimate exist; the sprint and card split happens after Go.
A milestone must be something the user can run/read/test, but not the full product. Show milestones with the plan; user may add/remove/reorder.

Run mode was set in Phase 1 (changeable anytime): **Milestones** (default) stops at each milestone; **Final only** keeps iterating: one progress line per sprint, a check-in every 3 sprints (see Run limits), the full report at the end; 🔴 blockers still stop.

## Run limits (both modes)
- The plan states a rough estimate (≈N sprints, ≈M agent runs) and refines it per sprint. Keep `sprints_done` and `agent_runs` counters in `sprint-state.md`, updated after each sprint.
- **Final only** never runs unbounded: after every 3 sprints, print one check-in line (done / left / estimate / full path of `sprint-state.md`) and wait for `Continue / stop` (`stop` = write `sprint-state.md`, print its full path, stop; keep the file so the run can resume). The user can change the interval ("check in every 5 sprints") or lift it ("no limit").
- Baseline = the estimate confirmed at Go, stored in `sprint-state.md` as `baseline_runs`; per-sprint refinements never move it. If `agent_runs` passes `baseline_runs` by 50%, stop and re-confirm as a 🟡 change; the re-confirmed estimate becomes the new baseline.

## Task card (one agent, self-contained)
```
CARD #n [Sprint k]  AGENT / SKILL / MODEL
GOAL · CONTEXT (only needed files/diffs) · CONSTRAINTS · OUTPUT (short) · DONE WHEN · DEPENDS
```
If a task can't be split without the user (architecture unknowns), stop: 🔴 with options + ★ (one question at a time). Minor gaps -> 🟡 assumptions.

## Sprint rules
- Order as applicable: Architect -> Developer -> Tester -> Reviewer (a matching reviewer agent, or the `code-review` skill if none is installed; before each milestone report, for non-trivial code). A Tester/Reviewer card must finish before each milestone report.
- Max 2 agents in parallel, only if cards touch different files and have no dependency.
- A card failing twice, a blocked dependency, or a 🔴 pauses the sprint and goes to the user.
- Never run one huge pass; cut into more sprints.

## Context management
- Agents get only their card + needed files; they return short results, raw output goes to files (reference by path).
- Keep a rolling `sprint-state.md` (goal, milestones, counters, done cards, decisions, open issues) in the session scratchpad, never in the project tree. Each sprint starts from it. Delete it only after the final report is accepted. Whenever a milestone report, check-in or final report is shown, write `awaiting: <milestone n report | check-in | final report>` to it, with the shown text verbatim beside it (re-show that exact text on resume); clear it once the user answers (`pause`/`stop` leave it set). On resume, re-show that report or prompt first and wait for the user before doing anything else.
- Agent lifetime: default = fresh agent per card (context = card + needed files only). Message an earlier agent again (follow-up) only for a card that directly builds on its previous one within the same sprint. Never message agents from earlier sprints; start a fresh agent from card + `sprint-state.md`, never from old conversation.
- If an agent's context grows large, stop messaging it and start a fresh one from state file + card. Compact after each sprint (one line per card).
- PM budget rules (keep the PM's own context flat): don't read raw agent output or source files, only their ≤10-line results and file paths; the PM may run a card's VERIFY command itself and read its short result; never paste diffs, logs or test output into the chat, link the file; the state file is the source of truth, not the conversation; each card result is distilled to one line in the state file and then forgotten.
- Milestone compaction (once per milestone, after the report is approved): 1) update `sprint-state.md` so it alone can restart the project (goal, milestone status, decisions, open issues, next 1–2 sprints, route/model choices); 2) tell the user to run the ready-made command `/compact keep: goal, route, <full path of sprint-state.md>, next milestone plan; drop: agent outputs, old sprint details` (the skill cannot run /compact itself; if the user prefers, `/clear` + "continue the prompt-gate run from <full path>" also works; always print the real full path, never a placeholder); 3) after compaction, resume by re-reading only `sprint-state.md`. Final-only mode has no milestone stops: write the state file after every sprint and rely on auto-compact, mentioning the manual command once if context looks large. In every mode, print the full path of `sprint-state.md` in the reply to Go, so the user has it if auto-compact drops it.

## Sprint summary (≤6–8 lines, auto-continue if no 🔴)
```
SPRINT 2 DONE  3/3 cards · milestone 2 at 60%
🟢 DONE ...   🟡 CHANGED ...   [🔴 NEEDS YOU ...]   NEXT ...
```
Final-only mode: shorten to a progress line.

## Milestone report (Milestones mode: STOP and wait)
```
MILESTONE n/N  <name>
🟢 DONE      what was delivered
🧪 TESTS     pass/fail counts, failures with one-line cause, what was NOT tested
🟡 1 DECISION  made without the user (number each line)
🔵 LEFT      remaining work, rough sprint count
VERIFY       exact command/file/link + expected result
DECIDE       Approve to start milestone n+1?
→ Approve / change # / pause / switch to Final-only
```
`change #` revises that numbered 🟡 decision. `pause` = write `sprint-state.md`, print its full path, stop.
On approval, do the milestone compaction step (see Context management) before starting the next milestone.
Report failing tests, skipped checks and gaps honestly. Changes requested -> new cards. Final report = same format with LEFT empty + short change summary; its DECIDE line is `Accept and close?` with menu `Accept / change # / pause`. Only after Accept, delete `sprint-state.md`.
