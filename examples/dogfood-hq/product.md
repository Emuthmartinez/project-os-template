# Product Roadmap & Scope — project-os-template

## 1. Module Prioritization Matrix
| Module | Status | Scope & Rationale |
| :--- | :--- | :--- |
| **Core HQ Docs + `00-manifest.yaml`** | **ELEVATE** | Single source of truth for strategy, product, architecture, data model, rubric, optional monetization, `decision-log.md`, and `founder_altitude` / `operator_profile` Board-Mode protocol. |
| **Portable Agent Skills (`.agents/skills/`)** | **ELEVATE** | Twelve progressive-disclosure skills: seven `hq-*` setup, governance, and proactive upstream skills (`hq-concierge`, `hq-upstream`, `hq-bootstrap`, `hq-adopt`, `hq-backlog-sweep`, `hq-schema-review`, `hq-pre-pr-check`) and five `convey-*` communication procedures. |
| **Two-Stage CI Guard (`hq-guard.yml`)** | **ELEVATE** | Deterministic DDL/schema gate (zero LLM cost) + manifest-aware semantic invariant guard. |
| **Real-World Examples (`examples/`)** | **PRODUCTIZE** | Filled examples for Pure OSS (`dogfood-hq`) and Any Traditional / Pen-and-Paper / Voice-First Business (`manual-business-ops-hq`) so technical and non-technical users see "good" immediately. |
| **Custom Web Dashboard / SaaS Wrapper** | **FREEZE** | Explicitly out of scope. Git + Markdown + GitHub Actions is the product. |
| **Vendor-Specific Agent Plugins / Hooks** | **FREEZE** | Keep strictly portable; do not maintain bespoke forks per IDE/CLI. |

## 2. Surface Area Discipline
- **Standalone Core:** Works with zero paid SaaS, zero external databases, and zero npm/pip install steps.
- **Keep `AGENTS.md` Lean:** Always-loaded house rules stay under 400 words; all multi-step procedures live in on-demand `SKILL.md` skills to prevent context bloat.
