# Issue & PR Triage Rubric — project-os-template

| Signal / Category | Verdict | Enforcement Rule |
| :--- | :--- | :--- |
| Adds heavy CLI/framework dependencies | **CANCEL** | Keep template pure Markdown + YAML + stdlib Python. |
| Stuffs long procedures into `AGENTS.md` | **RE-SCOPE** | Extract into a dedicated `SKILL.md` under `.agents/skills/` to preserve progressive disclosure. |
| Breaks portability across Claude Code / Codex / Cursor / Gemini CLI | **RE-SCOPE** | Use `.agents/skills/` + symlinks and core `agentskills.io` spec only. |
| Proposes a new niche industry pack without 3+ requests | **FREEZE** | Fails Rule of 3; keep routing branches focused on universal market classes. |
