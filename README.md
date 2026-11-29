# prompt-gate

[![License: MIT](https://img.shields.io/github/license/Krab1/prompt-gate)](LICENSE)
[![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FKrab1%2Fprompt-gate%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=version)](.claude-plugin/plugin.json)
[![Last commit](https://img.shields.io/github/last-commit/Krab1/prompt-gate)](https://github.com/Krab1/prompt-gate/commits/main)
[![Stars](https://img.shields.io/github/stars/Krab1/prompt-gate?style=flat)](https://github.com/Krab1/prompt-gate/stargazers)

A [Claude Code](https://claude.com/claude-code) skill that makes sure every non-trivial prompt is **structured, confirmed and routed** before any work starts, then runs the work as a **project manager that only delegates**, in small sprints and milestones.

> Vague prompt in → clear brief → right model/skill/agent → sprint-by-sprint delegated execution → milestone reports you can verify.

## Why

Short prompts usually lack role, constraints, context and a definition of done. The agent guesses, and you find out after the work is done. `prompt-gate` moves the guessing to the front: you see every assumption first, in a few lines, and fix it with one reply.

## How it works

Three phases, always in this order.

### 1. Prompt Gate: structure the prompt
The request is parsed into **Role, Goal, Context, Constraints, Output, Done-when, Assumptions** and shown as one short color-coded block. Only what can't be inferred is asked. Each 🔴 **needs-you** item is a separate question, asked one at a time with 2–3 predefined answers plus a custom one:

```
🔴 Language?       Go (Recommended) · Rust · TypeScript · Other…
🔴 Source?         Paste URL · Local file · Search the web · Other…
🔴 Output format?  Markdown · PDF · HTML · Other…
```

For a small task, one short block remains for approval after the answers (large tasks skip it and confirm once in Phase 2):

```
🔵 GOAL      Add retry logic to upload service
🟡 1 ASSUME  Backoff: exponential, no jitter
🟡 2 ASSUME  Scope: upload package only
🟢 TOPICS    Role: Go engineer · Language: Go (you chose) · Done: tests pass
→ Go / edit # / cancel
```

Reply `edit 1: use jitter` or just `go`.

| Marker | Meaning | Your action |
|---|---|---|
| 🔵 | Goal / what's left | Confirm |
| 🔴 | Needs you (info missing, max 3) | Pick or answer |
| 🟡 | Assumption Claude made | Review, override |
| 🟢 | Clear / inferred | Skim |
| 🟠 | Choice between several valid options | Pick |
| 🟣 | Optional extra | Opt in or ignore |
| 🧪 | Test results | Read |

If emoji don't render, text tags are used instead: `[GOAL] [NEEDS] [ASSUME] [OK] [PICK] [OPT] [TESTS]`.

### 2. Prompt Manager: route the task
Once the questions are answered, Claude acts as **Prompt Manager** and decides *who* does the work, without doing it:

- **Model:** haiku for mechanical work, sonnet for normal builds, opus for planning, review, security and ambiguous work (chosen by role, not by project size).
- **Skill / agent:** chosen from what is actually installed. If several fit, you get a short pick list (max 3) with one line per option and a ★ recommendation. It never silently picks between near-equal options.
- **Visual design:** the skill mentions an optional *draft-off*: the same trimmed prompt goes to each candidate skill for a small draft, and you pick the winner. It notes the extra token cost and lets you decide.
- **Nothing fits?** A `GET MORE` suggestion offers skills or plugins you don't have (see [Suggested sources](#suggested-sources)). Nothing is installed without your explicit yes.
- The result is the **Finalized Prompt** (role, goal, context, constraints, output, done-when, confirmed assumptions, route). It is always printed in full after all your answers and picks are applied, before any delegation starts. For large tasks it is the single confirm. Reply with changes and it is reprinted.

### 3. Senior Project Manager: delegate in sprints
The PM **never builds, edits, tests or designs anything itself**. It splits the Finalized Prompt into task cards and starts a specific agent + skill for each.

```
Project → Milestones (2–5) → Sprints (2–4 cards) → Task cards (1 agent each)
```

- **Task cards** are self-contained prompts: agent, skill, model, goal, minimal context, constraints, output, done-when, dependencies.
- **Sprints** run small chunks, usually Architect → Developer → Tester → Reviewer. At most **2 agents in parallel**, only when their files don't overlap.
- **Can't split cleanly?** The PM stops and asks you with options instead of guessing architecture.
- **Milestones** are things you can run, read or test but that aren't the final product. In the default *Milestones* mode the PM stops and reports; in *Final only* mode it keeps iterating and only blockers stop it, plus a check-in after every 3 sprints so a run can't go on unbounded. The plan always states an estimate (sprints, agent runs).

Milestone report:

```
MILESTONE 2/4  API works with test data
🟢 DONE      Endpoints /upload, /status · retry logic
🧪 TESTS     14 pass · 1 fail (upload timeout) · not tested: auth
🟡 1 DECISION Backoff exponential, cap 30s
🔵 LEFT      Auth, UI, deploy config (~3 sprints)
VERIFY       Run: <command> · Expect: <result>
DECIDE       Approve to start milestone 3?
→ Approve / change # / pause / switch to Final-only
```

## Context management

The manager's context is kept flat on purpose:

- Agents get only their card and the files they need, and return short results. Raw output goes to files, referenced by path.
- A rolling `sprint-state.md` (kept outside the repo tree, in the session scratchpad) is the source of truth (goal, milestones, decisions, open issues). It is deleted only after you accept the final report.
- Default is a **fresh agent per card**. An agent is reused only when a card directly builds on its previous one in the same sprint. Agents from earlier sprints are never messaged again; each sprint starts fresh from the card and state file.
- **Once per milestone**, after you approve the report, the PM updates the state file and gives you a ready command to run, because a skill can't run `/compact` itself:

```
/compact keep: goal, route, <full path of sprint-state.md>, next milestone plan; drop: agent outputs, old sprint details
```

## Install

Install as a Claude Code plugin. In a session, run:

```
/plugin marketplace add Krab1/prompt-gate
/plugin install prompt-gate@prompt-gate
```

Start a new session so the skill list refreshes. A small session-start hook reminds Claude to run the skill first on every non-trivial task, and you can run it yourself with `/prompt-gate:prompt-gate`. To skip the gates, say `skip prompt check` (the hook still fires at each startup, resume, `/clear` and compact); `/plugin disable prompt-gate@prompt-gate` turns off the skill and the hook together.

Prefer a plain skill without the plugin system? Copy the `skills/prompt-gate/` folder into `~/.claude/skills/` (no session-start hook, so invoke it yourself).

## Usage

| You say | Effect |
|---|---|
| any non-trivial task | Phase 1 brief appears first |
| `go` / `edit 2: ...` / `cancel` | Confirm, change a numbered line, or drop the task |
| `skip prompt check` / `just do it` | Bypass the confirm gates for the current task, or the session if you say so (real blockers still stop) |
| `switch to Final-only` | PM stops pausing at milestones |
| `pause` / `stop` (at a report or check-in) | Saves `sprint-state.md` and prints its path |
| `continue the prompt-gate run from <path>` | Resumes a paused run at the open report or check-in |

Skipped automatically: pure questions, one-line fixes, read-only reviews, built-in slash commands (e.g. `/compact`), delegated subagents, unattended runs (scheduled, /loop, headless; assumptions are logged), and input that is already a Finalized Prompt or task card (prevents the gate re-triggering inside delegated work). Running `/prompt-gate:prompt-gate` yourself always runs the gate, even for a question or read-only review. The skip conditions in `SKILL.md` are the single source of truth; this list is a summary.

**Small vs large:** a small task (≤2 files, inline or one agent) gets a single combined confirm (brief + route) and runs inline, with no PM plan or milestones. Large tasks (≥3 files, ≥2 agents, or a new module) run the full three phases, and a CLAUDE.md Architect/Plan trigger (new module, a feature or refactor spanning ≥3 files) forces Large.

## Suggested sources

When nothing installed fits, the skill suggests from known popular repos first (skipping what you already have): [anthropics/skills](https://github.com/anthropics/skills), [mattpocock/skills](https://github.com/mattpocock/skills), [obra/superpowers](https://github.com/obra/superpowers), [affaan-m/ECC](https://github.com/affaan-m/ECC), [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills), [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail), plus the curated lists [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) and [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills). It verifies a repo still exists before suggesting it, and installs nothing without your explicit approval.

## Customize

The core flow is in [`skills/prompt-gate/SKILL.md`](skills/prompt-gate/SKILL.md); the project-manager phase and the suggested-sources list are loaded only when needed from [`pm.md`](skills/prompt-gate/references/pm.md) and [`sources.md`](skills/prompt-gate/references/sources.md), which keeps the always-loaded part small. Edit them to change the color code, caps (max 3 🔴 questions, 2 parallel agents, 2–4 cards per sprint), model rules, or the known-repos list. When you change the skill, bump `version` in `.claude-plugin/plugin.json` (the only place it is set), otherwise installed copies may not update. It refers to `ecc:`-style role agents (planner, reviewer, tdd-guide) where available and falls back to `general-purpose` agents when they aren't installed.

## Limitations

- It is a prompt-level skill: behavior depends on the model following `SKILL.md`, not on enforced code.
- It can't run `/compact` or install anything by itself; both need you.
- Milestone quality depends on the agents and skills you have installed.

## License

[MIT](LICENSE)
