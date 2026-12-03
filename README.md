# project-os-template

A drop-in operating system for software projects and real-world businesses run with AI agents. It gives every workspace three layers:

1. `AGENTS.md`: short house rules every agent reads first. `CLAUDE.md` and `GEMINI.md` are symlinks to it.
2. `.agents/skills/`: twelve portable skills in the open [Agent Skills](https://agentskills.io) format. `.claude/skills` is a symlink to the same folder.
3. `.github/workflows/hq-guard.yml`: two CI checks. A regex schema gate blocks unapproved DDL and needs no keys. An optional LLM review checks each PR diff against `docs/hq/` with any provider you choose.

`docs/hq/` holds the project plan (manifest, strategy, product, architecture, data model, rubric, monetization, and decision log) as placeholder templates. It works for B2B, B2C, B2B2C, Marketplace, DevTool-API, Physical-Digital, Real-World-Ops (traditional, voice-first, or pen-and-paper businesses in Google Drive & Sheets with zero code), Open-Core, Pure OSS, and Internal projects. The skills work across coding and live voice/phone agents (Claude, ChatGPT/Codex, Cursor, Gemini, Muse, and VS Code).

## Skills

| Skill | Use it when |
| :--- | :--- |
| `hq-concierge` | Onboarding any non-technical, voice-first, or pen-and-paper business into Google Drive & Sheets. Interviews one question at a time over phone/voice or chat, adapts to physical habits first (mailed checks, bank runs, paper logs), and removes typing homework. |
| `hq-upstream` | Handling operational or product asks. Completes the immediate request first, scans sibling accounts/records one level upstream for root causes/deadlines, and proposes mechanisms or optional upgrades only when earned. |
| `hq-bootstrap` | Starting a new software project. Runs the routed founder interview and fills `docs/hq/`. |
| `hq-adopt` | Adding the template to an existing codebase. Reads the code and schema, flags drift, and asks only about gaps. |
| `hq-backlog-sweep` | Triaging issues. Gives each one KEEP, RE-SCOPE, FREEZE, or CANCEL. |
| `hq-schema-review` | Before any table, column, role, policy, or SQL function change. |
| `hq-pre-pr-check` | Right before opening a PR. Runs the CI rules locally. |
| `convey-decision-door` | Resolve reversible decisions; present genuine founder/owner decisions in four plain-English lines (or brief spoken choices on voice calls). |
| `convey-status-pulse` | Report exceptions, weekly owner check-ins, or completed outcomes with zero homework. |
| `convey-incident-coe` | Lead with verified impact and fix the mechanism after incidents. |
| `convey-proposal-narrative` | Work backward from the outcome and show what can be cut or reused. |
| `convey-external-draft` | Prepare copy-ready or read-aloud third-party messages (customers, vendors, partners, CPAs) for human approval. |

## Board-Mode & Non-Technical Owner Governance

With `governance.founder_altitude: board-level` in `docs/hq/00-manifest.yaml`, agents stop asking about reversible work. They decide Two-Way Doors, ship/stage safely, and log those choices in `docs/hq/decision-log.md`. They only ping humans for One-Way Doors (money, agreements, pricing, deletions, or external messages) using a 4-line plain-English memo. With `governance.operator_profile: non-technical`, agents drop all jargon, pace live phone/voice calls one question at a time, wrap around existing physical workflows (mailed checks, bank deposits, paper receipts) before suggesting process changes, and extract structured rows from voice notes or photos.

## Portfolio and Recurring Operations

The [Operating Model](docs/operating-model.md) covers the optional Drive HQ hierarchy, non-technical voice- and paper-friendly Drive mode, one execution tracker, single owners, expiring work claims, function heartbeats, and the four-tab capabilities registry. It is an adoption guide; this template does not deploy a watchdog, provision access, or require a paid service.

## Option A: New software project (60 seconds)

1. Click **Use this template** on GitHub and clone the new repo.
2. Do the one-time GitHub setup below. The LLM provider is optional.
3. Open the repo in your coding agent and say: "Bootstrap this project HQ."
4. The agent runs `hq-bootstrap`, interviews you one phase at a time, and fills `docs/hq/` before it writes any code.

## Option B: Existing codebase (60 seconds)

1. Copy `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.agents/`, `.claude/`, `docs/hq/`, `docs/operating-model.md`, and `.github/workflows/hq-guard.yml` into your repo.
2. Do the one-time GitHub setup below.
3. Open the repo in your coding agent and say: "Adopt HQ for this existing project."
4. The agent runs `hq-adopt`. It reads your code and schema without changing them, lists current drift, asks a short set of gap questions, and drafts `docs/hq/`.

`hq-guard.yml` only checks the PR diff, so existing files don't fail CI.

## Option C: Any non-technical or pen-and-paper business (Google Drive + voice or chat, zero code)

1. Share this repo or its companion Google Drive starter folder (starting with `Start Here` and `Agent Context/`) with your AI assistant.
2. Send *"Use this to help me run my business"*—then either chat or hop on a live voice/phone call with your assistant.
3. The agent runs `hq-concierge` and `hq-upstream`: it talks with you naturally starting from the outcomes you want off your plate, adapts around how you physically work today (mailed checks, bank runs, paper invoices, phone orders) before proposing changes, sets up a clean `[Business Name] — HQ` folder and 4-tab Master Sheet in Drive, logs voice recaps and photos for you, and gates every external message or money/agreement call on your approval.

## One-time GitHub setup

### 1. Pick an LLM provider (optional)

The `Deterministic Schema & DDL Gate` job always runs and needs no keys. The `Semantic HQ Invariant Guard (Optional)` job uses the first provider it finds. With no key set, it prints a skip message and passes.

Add any one provider secret under **Settings > Secrets and variables > Actions**, at the repo or org level, or leave them all unset to skip the LLM review. The three variables are optional and go on the **Variables** tab; they override the provider, model, or endpoint.

| Name | Type | What it does | Default model |
| :--- | :--- | :--- | :--- |
| `GEMINI_API_KEY` | Secret | Uses Google Gemini. Checked first. | `gemini-2.5-flash` |
| `OPENAI_API_KEY` | Secret | Uses OpenAI. Checked second. | `gpt-4.1-mini` |
| `ANTHROPIC_API_KEY` | Secret | Uses Anthropic. Checked third. | `claude-sonnet-4-5` |
| `LLM_API_KEY` | Secret | Uses any OpenAI-compatible endpoint, such as OpenRouter, Groq, or Ollama. Needs `HQ_GUARD_BASE_URL`. For Ollama, any non-empty value works. | `gpt-4.1-mini` |
| `HQ_GUARD_BASE_URL` | Variable | Base URL for `LLM_API_KEY`, for example `https://openrouter.ai/api/v1`. The job calls `<base>/chat/completions`. | n/a |
| `HQ_GUARD_MODEL` | Variable | Overrides the default model for whichever provider runs. | n/a |
| `HQ_GUARD_PROVIDER` | Variable | Pins a provider: `gemini`, `openai`, `anthropic`, or `openai-compatible`. Set to `off` to skip the LLM review even when a key exists. | n/a |

### 2. Create the `schema-approved` label

A human adds it to a PR after reviewing a schema change. It lets `CREATE TABLE`, `CREATE ROLE`, SQL functions in ordered migrations, and `_v2`/`_v3` RPCs through the schema gate.

### 3. Require the checks on `main`

After the workflow has run once, mark both checks as required in branch protection:

- `Deterministic Schema & DDL Gate`
- `Semantic HQ Invariant Guard (Optional)`

Branch rules, labels, secrets, and variables don't copy to repos made from a template. Repeat these steps in each new repo.

## Windows

`CLAUDE.md`, `GEMINI.md`, and `.claude/skills` are symlinks. To keep them as symlinks on Windows, turn on Developer Mode, then clone with:

```bash
git clone -c core.symlinks=true <repo-url>
```

For a repo you already cloned:

```bash
git config core.symlinks true
git checkout -- CLAUDE.md GEMINI.md .claude/skills
```

If symlinks aren't available, copy the files instead:

```powershell
Copy-Item AGENTS.md CLAUDE.md -Force
Copy-Item AGENTS.md GEMINI.md -Force
Remove-Item .claude\skills -Force -Recurse -ErrorAction SilentlyContinue
Copy-Item .agents\skills .claude\skills -Recurse
```

Copies don't stay in sync. Edit `AGENTS.md` and `.agents/skills/`, then copy again.

## Examples

- `examples/dogfood-hq/`: filled HQ for this repo (an open-source `DevTool-API` project with monetization turned off).
- `examples/manual-business-ops-hq/`: universal Google Drive & Sheets Business HQ (`drive-sheets-hq`, `operator_profile: non-technical`) for any traditional, voice-first, or pen-and-paper business (services, trades, retail/wholesale, clinics, hospitality, or asset management), including voice/check/mail adaptation and the 4-tab Master Business Tracker.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). `.github/CODEOWNERS` assigns every file to @Emuthmartinez.

## License

[MIT](LICENSE)
