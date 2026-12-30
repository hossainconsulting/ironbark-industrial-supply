# Ironbark Industrial Supply org baseline (30 December 2026)

Date: 30/12/2026 (Australia/Sydney). Org alias: `ironbark` (Developer Edition). Read-only baseline check — no org settings, metadata or records modified.

## Company Information snapshot (30/12/2026)
- Developer Edition (`USA876`), `en_AU`, `Australia/Sydney` (AEDT), `AUD` (multi-currency off), Fiscal Year July.
- Data space: **86 KB (2%)** · File space: **17 KB (0%)** · API requests (24h): **0 / 15,000** · Streaming: **0 / 10,000**.
- Active licences: Salesforce **2 / 4 used (2 remaining)** · Analytics Cloud Integration User **2 / 2** · Chatter Free **1 / 5,000** · External Apps Login **0 / 40** · Salesforce Integration **0 / 1**.
- Prior CLI readiness recheck (20/12/2026): `0` Accounts, `0` Opportunities.
- **CLI check (30/12/2026, `salesforce-dev`):**
  - `Lead` count: **`0`**.
  - `Product2` count: **`17`** — all **stock Salesforce Developer Edition sample products** (`IsActive = true`, blank `Family`): 9 GenWatt generators (`GC1020`–`GC5060`), 4 Installation tiers (`IN7020`–`IN7080`), 4 SLA tiers (`SL9020`–`SL9080`). Recommendation: **deactivate** (do not delete) before Sprint 2 quoting and use a dedicated Ironbark AUD price book for industrial parts.

## Sprint 1 deliverable prepared
- Design: [`deliverables/sprint-1-sales-process-design.md`](../../../deliverables/sprint-1-sales-process-design.md) — Opportunity Sales Processes & Record Types, aligned stages & exit criteria, 5-state territory model design, Collaborative Forecasting structure, and Agentforce for Sales readiness gates.
- Metadata (`force-app/` + `sfdx-project.json`, API `67.0`): `OpportunityStage` standard value set (fixed `<forecastCategory>` enum from `Commit` to `Forecast`), `Loss_Reason__c`, `Repeat Supply Process` / `Contract Tender Process`, `Repeat_Supply` / `Contract_Tender` record types, and 3 exit-criteria validation rules.
- **Deployed to `ironbark` (30/12/2026, `salesforce-dev`):**
  - Initial dry-run (`0Afbm00000tljBiCAI`) failed 6/9 because Metadata API requires `<forecastCategory>Forecast</forecastCategory>` instead of `Commit`.
  - Fixed in `853c30f`.
  - Re-run dry-run (`0Afbm00000tlrnZCAQ`): **Succeeded (9/9 components)**.
  - Live deploy (`0Afbm00000tlru1CAA`): **Succeeded (9/9 components)** — 8 Created, 1 Changed (`OpportunityStage`).
  - Functional validation-rule tests and Enterprise Territory Management enablement/deployment remain pending.

## Privacy
- No Org IDs, Setup URLs, usernames, tokens, real customer data or raw screenshots included.
