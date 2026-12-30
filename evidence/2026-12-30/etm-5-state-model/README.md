# Ironbark Sprint 1 — Enterprise Territory Management (5-state model)

Date: 30/12/2026 (Australia/Sydney). Org alias: `ironbark` (Developer Edition). **Metadata prepared on draft PR — not deployed yet.**

## Components prepared
1. **ETM Settings** (`force-app/main/default/settings/Territory2.settings-meta.xml`) — `enableTerritoryManagement2 = true` plus default Account (`Edit`), Contact (`Edit`), Opportunity (`Read`), Case (`Read`) access levels.
2. **Territory Types (`3`):** `National` (priority 1), `State` (priority 2), `Segment` (priority 3).
3. **Territory Model (`1`):** `Ironbark_Australia` (*Ironbark Australia*).
4. **Territories (`8`):** `AU_National` → `NSW` (`NSW_Major_Accounts`, `NSW_Regional_and_Branch`), `VIC`, `QLD`, `WA`, `SA`.
5. **Account Assignment Rules (`5`):** `NSW_Accounts`, `VIC_Accounts`, `QLD_Accounts`, `WA_Accounts`, `SA_Accounts` (matching `Account.BillingState` abbreviation or full state name, associated with each state territory).

## Two-step deploy (run on `salesforce-dev`)

Step 1 enables Enterprise Territory Management:
```bash
git fetch origin && git checkout antigravity/sprint-1-etm-20261230 && \
sf project deploy start --dry-run -o ironbark -d force-app/main/default/settings/Territory2.settings-meta.xml && \
sf project deploy start -o ironbark -d force-app/main/default/settings/Territory2.settings-meta.xml
```
*(If Salesforce rejects enabling `Territory2Settings` via API, toggle **Setup → Territories → Territory Settings → Enable Enterprise Territory Management** manually, then run Step 2.)*

Step 2 deploys the types, model, 8 territories, and 5 assignment rules:
```bash
sf project deploy start --dry-run -o ironbark -d force-app/main/default/territory2Types -d force-app/main/default/territory2Models && \
sf project deploy start -o ironbark -d force-app/main/default/territory2Types -d force-app/main/default/territory2Models
```

## Post-deploy note
- Newly deployed territory models start in **`Planning`** state. Verify the hierarchy and rule associations first, then activate `Ironbark Australia` in Setup → Territory Models (or via `Territory2Model.State = 'Active'`).
- No Org IDs, Setup URLs, usernames, tokens or raw screenshots included.
