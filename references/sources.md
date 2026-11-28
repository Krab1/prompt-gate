# GET MORE — suggesting skills/plugins the user doesn't have

Use when routing finds no match or only a weak one.

1. Check what's installed first; only then offer a 🟣 `GET MORE` line.
2. Search: plugin catalog (SearchPlugins / SuggestPluginInstall), standalone skills (SuggestSkills, `find-skills` for GitHub skillsets), connectors (suggest_connectors).
3. Show up to 3 results, one line each: what it does, source.
4. Known repos to suggest from first (skip any already installed; say "popular", never quote star counts):
   - anthropics/skills — official: pdf, pptx, xlsx, webapp-testing, mcp-builder
   - mattpocock/skills — TDD, diagnosing, code review, PRs
   - obra/superpowers — brainstorm, plans, debugging, TDD
   - affaan-m/ECC — agents + skills
   - addyosmani/agent-skills — engineering
   - DietrichGebert/ponytail — minimal code
   - travisvn/awesome-claude-skills, ComposioHQ/awesome-claude-skills — curated lists for browsing
5. Verify a repo still exists only for the 1–3 you actually suggest.
6. Never install anything automatically: installing downloads external code and needs the user's explicit yes (name + source).
7. The user can decline and use a one-off custom agent instead. Don't repeat a suggestion the user ignored this session.
