<!-- AGENT_PROMPT: Check 00-manifest.yaml -> routing.monetization_enabled. If false (pure OSS / internal), leave this file disabled. Before changing pricing or tiers, escalate to a human. -->

# Monetization & Pricing Strategy

> **Status:** `[enabled | disabled]` *(Mirrors `routing.monetization_enabled` in `00-manifest.yaml`. When `disabled`, CI skips all monetization and tier-gating checks.)*

## 1. Pricing Philosophy & Model
- **Revenue Model:** `[SaaS Subscription | Usage-Based | Freemium/IAP | Marketplace Take-Rate | Open-Core | Hybrid]`
- **Value Metric:** [Seats | Active Users | Transactions | API Calls | Workspaces | GMV %]
- Avoid flat "unlimited" pricing on resource-intensive or AI/multi-tenant infrastructure.
- *(Open-Core Only)* **Free Forever (OSS) Line:** [Explicit list of capabilities that stay open-source forever] vs. **Commercial/Cloud Line:** [Explicit list of server-gated paid capabilities].

## 2. Packaging / Tiers
| Tier | Target Segment | Price | Included / Gated Capabilities |
| :--- | :--- | :--- | :--- |
| **Free / Community** *(optional)* | [Individual / OSS / Trial] | **$0** | [Core standalone workflow + abuse/usage cap] |
| **Starter / Pro** | [Entry segment + cap] | **$[X] / mo** | [Core workflow] |
| **Growth / Business** | [Scaling segment + cap] | **$[Y] / mo** | [Starter + lock-in integrations, premium AI, MCP/API] |
| **Scale / Enterprise** | [Multi-org / high-volume] | **$[Z]+ / mo** | [Multi-workspace, SSO/RBAC, custom SLAs] |

## 3. Usage Expanders & Transaction / Fintech Layer *(optional)*
- **Overage / Metered Rate:** $[X] per [active unit / API call / transaction] above tier cap.
- **Phase 1 (High-Margin Software):** [Core subscription or integration lock-in]
- **Phase 2 (Transaction / Fintech / Marketplace Fee):** [Take rate or per-payout fee, explicitly sequenced after Phase 1]

## 4. Hard Financial & Margin Invariants (CI Enforced When `enabled`)
- **Server-Side Entitlement Gating:** Every paid/tier-gated capability must enforce a server-side plan/entitlement check.
- **No Unbilled Pass-Through Risk:** Never absorb unbilled card processing fees, unbounded LLM token costs on free tiers, or float customer payroll/escrow from operating accounts.
- **Revenue Recognition (ASC 606):** Book only software + platform/take-rate fees as revenue (agent model), never gross pass-through volume.
