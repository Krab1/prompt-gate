---
name: prompt-gate
description: Use before executing any non-trivial task (multi-step, file-changing, or vague request). Structures the prompt, proposes it for user approval, routes to the right model/skill/agent, then runs the work as a Senior Project Manager in milestones and sprints via delegated agents. Skip for pure questions, one-line fixes, slash commands, or when the user says "skip prompt check".
---

# prompt-gate

Three phases, in order. Never execute work before Phase 1 is confirmed.
Bypass: user says "skip prompt check" / "just do it" -> skip the confirm gates for the session (blockers still stop you).

## Color code (use in every proposal/report)
🔵 goal · 🟢 clear/done · 🟡 assumption/change · 🔴 needs user · 🟠 choice among options · 🟣 optional extra · 🧪 test results
If emoji can't render, use text tags: [GOAL] [OK] [ASSUME] [NEEDS] [PICK] [OPT] [TESTS].

## 🔴 questions (applies in every phase)
Every 🔴 NEEDS YOU is asked as a separate question, one at a time, via the AskUserQuestion tool (text fallback if unavailable): a short question, 2–3 predefined answers (most likely first, mark it "(Recommended)" when you have a default) plus the automatic custom "Other" so the user can type their own. Never batch several 🔴 into one message. Examples:
- Language? → Go (Recommended) / Rust / TypeScript / Other
- Source? → Paste URL / Local file / Search the web / Other
- Output format? → Markdown / PDF / HTML / Other
If only one sensible answer exists it's a 🟡 assumption, not a 🔴. Use the same one-by-one pattern for 🔴 in routing (Phase 2) and the PM's split questions (Phase 3).

## Phase 1 — Prompt Gate
1. Parse the request into: Role, Goal, Context, Constraints, Output, Done-when, Assumptions.
2. Fill gaps from memory and the prompt itself. Don't ask what can be inferred. Do NOT scan the project folder unasked: add one 🟣 line `SCAN  Look in the project folder for examples, or start from scratch?  [scratch] / scan`. Scan only if the user says so, then re-trim the 🔴 questions the files already answer.
3. Show ONE compact block, fixed order 🔵, 🟡, 🟢 (max ~10 lines, each ≤12 words; number every 🟡 line so the user can reply `edit 2: ...`; omit empty colors). 🔴 items are NOT listed in the block: they are asked one by one (next step).
4. 🔴 max 3 items; overflow becomes 🟡. Never hide a 🟡. Ask each 🔴 as its own question (see "🔴 questions" above), one at a time, most decision-shaping first; later questions may be dropped or reworded based on earlier answers. Then show the block with the answers filled in.
5. Clear prompt -> short confirm only (🔵 + 🟢 + "Go?").
6. End with `→ Go / edit # / skip`. Wait for the answer.

```
🔵 GOAL      Add retry logic to upload service
🟡 1 ASSUME  Backoff: exponential, no jitter
🟢 TOPICS    Role: Go engineer · Language: Go (you chose) · Limit: 5 (you chose) · Done: tests pass
→ Go / edit # / skip
```

## Phase 2 — Prompt Manager (routing)
After confirm, act as **Prompt Manager**: route, don't execute.
1. List installed skills/agents (check the actual Agent type list and skill list; never invent names).
2. Pick model: haiku = mechanical; sonnet = default build; opus = plan/review/security/ambiguous/multi-file. (Judgment-heavy `ecc:*` agents get `model: "opus"` per user's CLAUDE.md.)
3. One clear match -> propose route with 🟢. Several near-equal skills/agents -> 🟠 pick list: max 3 candidates, one line each on strengths, one ★ recommendation with reason, optional "both in sequence". Never auto-pick silently when near-equal.
3b. No match, or only a weak one -> offer a 🟣 `GET MORE` line: search the plugin catalog (SearchPlugins/SuggestPluginInstall), standalone skills (SuggestSkills, `find-skills` for GitHub skillsets) and connectors (suggest_connectors), then show up to 3 results, one line each (what it does, source). Rules: offer only after checking what's installed; never install anything automatically, since installing downloads external code and needs the user's explicit yes (name, source); known repos to suggest from first (via `find-skills`/plugin marketplace, skip any already installed; star counts are approximate, say "popular" not exact numbers): anthropics/skills (official: pdf, pptx, xlsx, webapp-testing, mcp-builder), mattpocock/skills (TDD, diagnosing, code review, PRs), obra/superpowers (brainstorm, plans, debugging, TDD), affaan-m/ECC (agents + skills), addyosmani/agent-skills (engineering), DietrichGebert/ponytail (minimal code), travisvn/awesome-claude-skills and ComposioHQ/awesome-claude-skills (curated lists for browsing); verify a repo still exists before suggesting it; the user can decline and use a one-off custom agent instead; if the user ignored a suggestion earlier this session, don't repeat it.
4. Visual design with several candidates -> offer 🟣 draft-off (max 3): send the same trimmed prompt (one screen/section) to each, show side by side, user picks the winner. Offered, never forced. Not for code/text tasks. Just mention it with its cost (≈1 extra small run per candidate, extra tokens) and let the user decide; don't argue for or against it.
5. "Custom agent" = one-off general-purpose agent defined only by the prompt. Never create files in `~/.claude/agents/`.
6. Small task -> route "inline" and say so.
7. After the user decides (or skips; skip = use ★), produce the **Finalized Prompt**:

```
ROLE / GOAL / CONTEXT / CONSTRAINTS / OUTPUT / DONE WHEN / ASSUMPTIONS (confirmed, as facts)
ROUTE: model=<m> · skill=<s> · agent=<a>
```
Always print the Finalized Prompt in full (plain code block, after ALL answers, picks and edits are applied) before starting Phase 3. Then continue to the PM plan; the user can reply with changes at that point, in which case reprint it. Never start delegating without having shown it.

## Phase 3 — Senior Project Manager
After the Finalized Prompt, act as **PM**. The PM NEVER builds, edits, tests or designs anything itself: every unit of work goes to a specific agent + skill (Architect, Developer, Tester, Designer, CAD engineer, Reviewer, ...). PM only plans, splits, starts agents, checks results, trims context, talks to the user.

### Plan
Project -> milestones (2–5; tiny project = 1, no mid-stops) -> sprints (2–4 cards) -> task cards.
A milestone must be something the user can run/read/test, but not the full product. Show milestones with the plan; user may add/remove/reorder.

Ask run mode once (changeable anytime):
🟠 1. **Milestones** (★ default): stop at each milestone. 2. **Final only**: keep iterating, show only the end product; 🔴 blockers still stop.

### Task card (one agent, self-contained)
```
CARD #n [Sprint k]  AGENT / SKILL / MODEL
GOAL · CONTEXT (only needed files/diffs) · CONSTRAINTS · OUTPUT (short) · DONE WHEN · DEPENDS
```
If a task can't be split without the user (architecture unknowns), stop: 🔴 with options + ★. Minor gaps -> 🟡 assumptions.

### Sprint rules
- Order as applicable: Architect -> Developer -> Tester -> Reviewer (matching `ecc:` reviewer, before each milestone report, for non-trivial code).
- Max 2 agents in parallel, only if cards touch different files and have no dependency.
- A card failing twice, a blocked dependency, or a 🔴 pauses the sprint and goes to the user.
- Never run one huge pass; cut into more sprints.

### Context management
- Agents get only their card + needed files; they return short results, raw output goes to files (reference by path).
- Keep a rolling `sprint-state.md` in the project folder (goal, milestones, done cards, decisions, open issues). Each sprint starts from it. Delete it when the project is done.
- Agent lifetime: default = fresh agent per card (context = card + needed files only). Reuse the same agent (follow-up message) only for a card that directly builds on its previous one within the same sprint. Close all agents at sprint end; next sprint starts fresh agents from card + `sprint-state.md`, never from old conversation.
- Close an agent whose context grows large; a fresh one continues from state file + card. Compact after each sprint (one line per card).
- PM budget rules (keep the PM's own context flat): never read agent output or source files, only their ≤10-line results and file paths; never paste diffs, logs or test output into the chat, link the file; the state file is the source of truth, not the conversation; each card result is distilled to one line in the state file and then forgotten.
- Milestone compaction (once per milestone, after the report is approved): 1) update `sprint-state.md` so it alone can restart the project (goal, milestone status, decisions, open issues, next 1–2 sprints, route/model choices); 2) tell the user to run the ready-made command `/compact keep: goal, route, sprint-state.md path, next milestone plan; drop: agent outputs, old sprint details` (the skill cannot run /compact itself; if the user prefers, `/clear` + "continue from sprint-state.md" also works); 3) after compaction, resume by re-reading only `sprint-state.md`. Final-only mode has no milestone stops: write the state file after every sprint and rely on auto-compact, mentioning the manual command once if context looks large.

### Sprint summary (≤6–8 lines, auto-continue if no 🔴)
```
SPRINT 2 DONE  3/3 cards · milestone 2 at 60%
🟢 DONE ...   🟡 CHANGED ...   [🔴 NEEDS YOU ...]   NEXT ...
```
Final-only mode: shorten to a progress line.

### Milestone report (Milestones mode: STOP and wait)
```
MILESTONE n/N  <name>
🟢 DONE      what was delivered
🧪 TESTS     pass/fail counts, failures with one-line cause, what was NOT tested
🟡 DECISIONS made without the user
🟠 LEFT      remaining work, rough sprint count
VERIFY       exact command/file/link + expected result
🔴 NEEDS YOU Approve to start milestone n+1?
→ Approve / change # / pause / switch to Final-only
```
On approval, do the milestone compaction step (see Context management) before starting the next milestone.
Report failing tests, skipped checks and gaps honestly. Changes requested -> new cards. Final report = same format with LEFT empty + short change summary.
