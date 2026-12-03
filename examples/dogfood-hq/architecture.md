# Technical Architecture — project-os-template

## 1. System Layers

1. **Layer 1 — Always-On Constitution (`AGENTS.md` + `CLAUDE.md` / `GEMINI.md` symlinks):** <500 words of boot rules, circuit breakers, and pointers to `docs/hq/`.
2. **Layer 2 — On-Demand Procedures (`.agents/skills/` + `.claude/skills` symlink):** Portable `SKILL.md` skills loaded via progressive disclosure only when a task matches.

3. **Layer 3 — Hard Enforcement (`.github/workflows/hq-guard.yml`):** Deterministic regex DDL gate (always on) + optional, provider-agnostic semantic LLM diff reviewer (Gemini, OpenAI, Anthropic, or OpenAI-compatible) reading `docs/hq/00-manifest.yaml`.

## 2. Hard Invariants
1. **Cross-Agent Portability:** Every skill must use only standard `agentskills.io` frontmatter (`name`, `description`) and plain-language instructions—never vendor-specific frontmatter tricks.
2. **Zero-Dependency CI:** `hq-guard.yml` uses only Python 3 standard library (`json`, `os`, `re`, `subprocess`, `urllib.request`) so it runs fast on any GitHub runner without `pip install` or `npm install`.
3. **Brownfield Safety:** `hq-adopt` is strictly read-only during discovery and NEVER modifies application code, deletes tables, or alters existing CI without explicit human approval.
4. **No Secret Leakage:** Skills and CI scripts never print environment variables, `.env` contents, or production credentials.

## Optional cross-project operations

[Operating model](../../docs/operating-model.md) defines portfolio routing, leases, completion heartbeats, and the registries as reusable patterns. The template itself does not need a cloud service, run a watchdog, or hold any workspace credentials.
