<!-- AGENT_PROMPT: Before adding a new module or feature to this roadmap, ask: (1) Which status does it earn (ELEVATE/MONETIZE/PRODUCTIZE/TIME-BOX/FREEZE)? (2) Does it pass the Rule of 3? (3) Does it require any build-ahead tables before a live caller exists? -->

# Product Roadmap & Scope

## 1. Module Prioritization Matrix
Every module carries one explicit status: **ELEVATE**, **MONETIZE** *(omit for pure OSS/internal)*, **PRODUCTIZE**, **TIME-BOX**, or **FREEZE**.

| Module | Status | Scope & Economic / Strategic Rationale |
| :--- | :--- | :--- |
| **[Core Value / Lock-In]** | **ELEVATE** | [Primary workflow driving retention, switching cost, or core utility] |
| **[Hard-ROI / Proof]** | **ELEVATE** | [Measurable cost savings, revenue proof, or trust/verification loop] |
| **[Premium / Pro / Cloud]** | **MONETIZE** | [Paid capabilities; deterministic UX over open-ended chat] |
| **[Acquisition / Expansion]** | **PRODUCTIZE** | [Onboarding, referrals, templates, or ecosystem integrations] |
| **[Bounded Partner Deliverable]** | **TIME-BOX** | [Explicit launch scope + freeze date] |
| **[Non-Core / Legacy]** | **FREEZE** | [Baseline maintenance only; zero new features, endpoints, or tables] |

## 2. Surface Area Discipline
- **Standalone Core:** The primary product (Web / Mobile / CLI / SDK) must work 100% standalone with zero external AI, connector, or bespoke partner setup.
- **AI UX Rule *(if applicable)*:** Prefer deterministic, one-click actions over open-ended chat interfaces.
- **External Agent / MCP / Plugin Rule:** Reuse exact core domain services and UI views; never create separate agent-only business logic or 1:1 CRUD parity tests that cause wrapper sprawl.
- **Zero Build-Ahead:** Never ship endpoints, workers, or database tables for unstarted phases or frozen modules.
