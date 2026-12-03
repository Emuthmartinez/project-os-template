# Strategy & Positioning — project-os-template

## 1. Identity & Classification
- **Project:** project-os-template
- **Owner / Entity:** Clueless Creations LLC
- **Mode:** `open-source`
- **Market Class:** `DevTool-API`
- **License:** `MIT`
- **Category:** Agent-Native Project & Business Operating System (Drop-in HQ + Skills + CI Guardrails)
- **Anti-Positioning (Never Call Ourselves):** "Prompt library", "AI boilerplate generator", "multi-agent orchestration framework", or "enterprise governance suite."
- **Top 4 Problems Solved:**
  1. **Agent-driven schema & architecture sprawl:** Stops parallel coding agents from creating hundreds of tables, duplicate endpoints, and unapproved migrations.
  2. **Strategy-to-code drift:** Forces every PR and ticket to stay aligned with positioning, scope boundaries, and unit economics via automated CI checks.
  3. **Tool lock-in across AI coding clients:** Uses open standards (`AGENTS.md` + `.agents/skills/` `SKILL.md` with `.claude/` symlinks) so one repo works identically in Claude Code, Codex, Cursor, Gemini CLI, and VS Code.
  4. **Founder question fatigue:** Stops agents from interrupting founders with low-level engineering questions or reversible Two-Way Doors by enforcing autonomous decision logging and jargon-free 4-line Board Memos for One-Way Doors.

## 2. Audience & Adoption
- **Primary Wedge (Core User):** Solo founders, indie hackers, small engineering teams, and non-technical real-world business owners running projects or operations with AI agents.
- **Distribution Multipliers:** GitHub Template ("Use this template"), shared Google Drive HQ starter folders (`hq-concierge`), `npx skills add` / `gemini skills install` directories, and brownfield adoption (`hq-adopt`) on existing repos.
- **5-Minute "Aha!" Path:**
  - *Greenfield Software:* Click "Use this template" → open repo in Claude Code / Codex / Cursor → say "Bootstrap this project HQ" → agent runs `hq-bootstrap` and locks `docs/hq/*` + CI guards.
  - *Brownfield Software:* Drop `.agents/skills/` + `docs/hq/` + `hq-guard.yml` into an existing repo → say "Adopt HQ for this codebase" → agent runs `hq-adopt`, audits existing sprawl/drift, and drafts `docs/hq/*` from reality.
  - *Non-Technical / Pen-and-Paper Business (Drive-First, Zero Code):* Point any Drive-connected agent at the starter folder → say "Use this to help me run my business" → agent runs `hq-concierge` + `hq-upstream`, interviews backward from outcomes in plain English, and sets up `Start Here`, one clean Master Sheet, and a separate `Agent Context/` folder.
- **Compatibility & Breaking-Change Policy:** Follow SemVer on template releases; stick strictly to the portable core `agentskills.io` frontmatter (`name`, `description`, `license`, `compatibility`) so skills never break across clients.

## 3. Scope Defense (OSS Maintainer Guardrails)
- **Rule of 3:** Do not add framework-specific templates (e.g., Rails-only, Terraform-only) or vendor-specific agent hacks unless 3+ real maintainers request them and they stay cleanly isolated in optional packs.
- **Hard Boundaries:**
  - Zero runtime dependencies beyond Python 3 stdlib (for CI scripts) and standard Markdown/YAML.
  - Never ship a proprietary CLI binary when a portable `SKILL.md` or GitHub Action suffices.

  - The semantic LLM guard in `hq-guard.yml` is strictly optional (auto-skips cleanly with zero API keys) and natively provider-agnostic (Gemini, OpenAI, Anthropic, or any OpenAI-compatible endpoint).

## 4. Current Cycle Milestones
- **v1.0 Public Launch:** Ship greenfield (`hq-bootstrap`) + brownfield (`hq-adopt`) + 3 operational skills (`hq-backlog-sweep`, `hq-schema-review`, `hq-pre-pr-check`) + two-stage `hq-guard.yml` verified across Claude Code, Codex, and Cursor.
- **v1.1 Ecosystem Adoption:** Publish 3 real-world filled examples (B2B SaaS, B2C/Marketplace, Pure OSS) and collect feedback from 10+ founders/maintainers adopting it on live repos.
