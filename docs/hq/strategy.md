<!-- AGENT_PROMPT: Before editing this file, verify changes against 00-manifest.yaml. If market_class or project_mode changes, re-run the matching Phase 1 branch of the `hq-bootstrap` skill and escalate to a human for approval. -->

# Strategy & Positioning

## 1. Identity & Classification
- **Project:** [Project Name] ([URL / Repo])
- **Owner / Entity:** [LLC / Corp / Maintainer / Foundation]
- **Mode:** `[commercial | open-core | open-source | internal]`
- **Market Class:** `[B2B | B2C | B2B2C | Marketplace | DevTool-API | Physical-Digital | N/A]`
- **License:** `[Proprietary | MIT | Apache-2.0 | AGPL-3.0 | BSL]`
- **Category:** [High-value category definition]
- **Anti-Positioning (Never Call Ourselves):** [Low-value or misleading labels to avoid]
- **Top 3 Problems Solved:**
  1. [Problem 1 — concrete cost, friction, or risk eliminated]
  2. [Problem 2]
  3. [Problem 3]

## 2. Market Mechanics & Audience
*(Keep the section matching `market_class` and delete unused subsections during bootstrap.)*

- **Primary Wedge (ICP 1 / Core User):** [Concrete segment + current painful workaround]
- **Distribution / Growth Loop (ICP 2 / Acquisition):** [Agencies, ecosystems, viral loop, SEO, or community channel]
- **[B2B2C Only] Three-Actor Boundary:** Platform → [Partner] → [End User]. Data ownership rule: [Rule].
- **[Marketplace Only] Supply vs. Demand & Leakage:** Constrained side: [Side]. Cold-start wedge: [Wedge]. Anti-leakage mechanic: [Mechanic].
- **[B2C Only] Retention & Cost-to-Serve:** Core habit loop: [Loop]. Max infra/AI cost per free MAU: [$X].
- **[DevTool-API / OSS Only] Adoption & Compatibility:** 5-minute Aha path: [Path]. Breaking-change policy: [SemVer / SLA].

## 3. Scope Defense & Partner Guardrails
- **Active Design Partner(s) / Anchor Users:** [Partner Name or "None"]
- **Rule of 3:** Do not build a bespoke workflow, config flag, or core abstraction for one customer/user unless at least 3 target users/buyers need it as a clean, configurable capability.
- **Hard Boundaries:**
  - Never hardcode customer/user IDs, tenant names, custom rates, or third-party datasets in core code.
  - Treat power-user/partner edge setups as non-representative of the default standalone user experience.
- **Required Terms:** [Commercial: IP ownership, case study rights, warm intros | OSS: DCO/CLA, plugin boundary]

## 4. Current Cycle Milestones
- **[Quarter / Release]:** [Core loop or reliability milestone]
- **[Quarter / Release]:** [Revenue, retention, or adoption milestone]
