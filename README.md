# project-os-template

A starter repo that gives a new project a written operating plan, an agent interview, and CI guardrails before any app code exists.

It works for these project types:

- B2B
- B2C
- B2B2C
- Marketplace
- DevTool-API
- Physical-Digital
- Open-Core
- Pure OSS
- Internal

## What's inside

| Path | Purpose |
| :--- | :--- |
| `AGENTS.md` | Rules every AI coding agent follows: boot sequence and circuit breakers. |
| `BOOTSTRAP.md` | Routed setup interview. The agent runs it once, fills in `docs/hq/`, then deletes it. |
| `docs/hq/00-manifest.yaml` | Routing profile: project mode, market class, persistence, risk flags. Agents and CI read it. |
| `docs/hq/strategy.md` | Positioning, audience, and market rules. |
| `docs/hq/product.md` | Module matrix and scope discipline. |
| `docs/hq/architecture.md` | System layers and hard invariants. |
| `docs/hq/data-model.md` | Schema rules: typed vs. generic zones, DDL vs. routines. |
| `docs/hq/rubric.md` | Issue and PR triage: KEEP, RE-SCOPE, FREEZE, CANCEL. |
| `docs/hq/monetization.md` | Pricing and tiers. Turned off for pure OSS and internal projects. |
| `.github/workflows/hq-guard.yml` | Two CI checks: a deterministic schema gate and an LLM review of the PR against `docs/hq/`. |

## How to use it

1. Click **Use this template** on GitHub to create your repo.
2. Point your AI coding agent at the new repo.
3. The agent finds `BOOTSTRAP.md` and runs the routed setup interview before it writes any code.

## One-time GitHub setup

Do this once per org, or per repo created from the template:

1. Add the secret `ANTHROPIC_API_KEY` at the org or repo level. To use Gemini or OpenAI instead, replace the HTTP request block in `.github/workflows/hq-guard.yml`.
2. Create the `schema-approved` label. A human adds it to a PR to let reviewed schema changes through the gate.
3. In branch protection for `main`, mark both checks as required:
   - `Deterministic Schema & DDL Gate`
   - `Semantic HQ Invariant Guard`

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
