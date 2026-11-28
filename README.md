# prompt-gate

A Claude Code skill that structures a prompt before any work starts, then routes and runs it in milestones.

1. **Prompt Gate**: turns a vague request into a short color-coded brief (goal, needs-you, assumptions) for approval.
2. **Prompt Manager**: picks model, skill and agent; asks you when several fit; optional draft-off for visual design.
3. **Senior Project Manager**: delegates every task to specific agents in small sprints, stops at milestones with a test report, keeps its own context small.

## Install

```
git clone <this repo> ~/.claude/skills/prompt-gate
```

Restart the session so the skill list refreshes. Say "skip prompt check" to bypass it for a session.
