# Sprint 1 — Sales process, territory model, forecasting & Agentforce readiness design

**Project:** Ironbark Industrial Supply (fictional national industrial parts distributor, 140 reps across 5 states)
**Org:** Developer Edition, alias `ironbark` (`USA876`, `en_AU`, `AUD`, `Australia/Sydney`, `0` Accounts, `0` Opportunities as of 20/12/2026)
**Status:** Design draft only — **no org settings, metadata, stages, territories or records changed yet.**

> **Simulation disclosure:** This is a fictional Sales Cloud Consultant (`Sales-Con-201`) training architecture. No real customer, revenue, or commercial pipeline data is represented.

## Problem statement
Ironbark runs forecasting in spreadsheets with no territory model, an unaligned stock set of 10 Opportunity stages (`0` Sales Processes, `0` Record Types, `0` Validation Rules per the 7 Dec baseline), and licensed Agentforce features that are not yet switched on.

## 1. Two Sales Processes & Opportunity Record Types

Industrial parts distribution sells differently across repeat MRO/branch supply and engineered capital/contract bids:

| Record Type (`DeveloperName`) | Sales Process | Target Stage Path (Probability / Forecast Category) |
|---|---|---|
| `Repeat_Supply` | Repeat Supply Process | `New Quote` (10% / Pipeline) → `Quoting` (30% / Pipeline) → `Approved / PO Pending` (75% / Best Case) → `Ordered` (90% / Commit) → `Closed Won` (100% / Closed) / `Closed Lost` (0% / Omitted) |
| `Contract_Tender` | Contract Tender Process | `Discovery` (10% / Pipeline) → `Qualification` (20% / Pipeline) → `Site Audit / Specs` (40% / Pipeline) → `Proposal & Pricing` (65% / Best Case) → `Commercial Review` (85% / Commit) → `Closed Won` (100% / Closed) / `Closed Lost` (0% / Omitted) |

### Planned exit-criteria validation rules (enforce stage discipline)
1. `Closed_Lost_Requires_Reason` — blocks `Closed Lost` when `Loss_Reason__c` is blank.
2. `Proposal_Requires_Amount_And_Products` — blocks `Proposal & Pricing` / `Approved / PO Pending` without `Amount > 0` and at least one Opportunity Product (`HasOpportunityLineItem = true`).
3. `Commit_Requires_CloseDate_And_NextStep` — requires `NextStep` and a non-past `CloseDate` on `Commit` / `Ordered` stages.

## 2. Five-state Enterprise Territory Management model

Instead of overloading the Role Hierarchy with regional sales assignments, use **Enterprise Territory Management (ETM)** so reps can cover accounts by state + account tier without reparenting the org chart:

```text
Ironbark Australia (Territory Model — Active)
├── NSW (State Territory)
│   ├── NSW Major Accounts
│   └── NSW Regional & Branch
├── VIC (State Territory)
├── QLD (State Territory)
├── WA (State Territory)
└── SA (State Territory)
```

- **Assignment rules (state-based):** route Accounts using `BillingState` (`NSW`, `VIC`, `QLD`, `WA`, `SA`).
- **Default Account access per territory:** View/Edit for assigned reps; keep Opportunity access scoped by territory once multi-user testing starts.
- **Note on Developer Edition licence limit:** `ironbark` has **2 / 4 Salesforce licences remaining**, so testing will reuse 2 test-user slots via role/territory swaps (same pattern verified on `tradelink`).

## 3. Collaborative Forecasting design

- Replace spreadsheet rollups with **Collaborative Forecasting** on **Opportunity Revenue (AUD)**, matching the July–June Australian fiscal year.
- Enable **Forecast Categories** (`Pipeline`, `Best Case`, `Commit`, `Closed`, `Omitted`) aligned to the two Sales Processes above.
- Compare **Role-based** vs **Territory-based** forecast views once Sprint 2 seeds synthetic `Product2`, `Pricebook2`, `Account`, and `Opportunity` records in AUD.

## 4. Agentforce for Sales readiness gates (Sprint 4+)

`Agentforce (Default)`, `Agentforce Service Agent Builder` and `Einstein Prompt Templates` are confirmed active in `ironbark`, but **do not enable AI features until core sales hygiene exists**:
1. Aligned stages + exit-criteria validation rules active.
2. Synthetic AUD product catalogue, Accounts, Contacts and Opportunities seeded across all 5 states.
3. Clean `Loss_Reason__c`, `NextStep` and Close Date hygiene verified via report/dashboard.
4. Define explicit guardrails for any Einstein Prompt Template (summarise recorded Opportunity notes only — never invent pricing, discounts or customer commitments).

## Acceptance checks before calling Sprint 1 done
- [ ] `Lead` and `Product2` counts verified read-only in `ironbark`
- [ ] `Repeat_Supply` and `Contract_Tender` Sales Processes and Record Types created and tested
- [ ] 3 exit-criteria validation rules active and verified on synthetic Opportunities
- [ ] `Loss_Reason__c` restricted picklist added
- [ ] Enterprise Territory Management enabled and 5-state territory hierarchy drafted/activated
- [ ] Every change recorded in `deliverables/build-log.md` with dated evidence under `evidence/`

## Open decisions for CEO before building in `ironbark`
1. Confirm the 2 Sales Processes (`Repeat_Supply` / `Contract_Tender`) and 5-state ETM hierarchy match your target Sales-Con-201 walkthrough.
2. Confirm whether to deploy Sprint 1 via **metadata (`force-app/`) + `sf project deploy`** or build manually in Setup.
3. Decide whether to close or update legacy open PR `#7` (`Evidence: Ironbark UI navigation and zoom baseline (2026-09-30)`).
