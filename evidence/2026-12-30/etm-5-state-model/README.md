# Ironbark Sprint 1 — Enterprise Territory Management (5-state model)

Date: 30/12/2026 (Australia/Sydney). Org alias: `ironbark` (Developer Edition). **ETM enabled in Setup and 17/17 territory components deployed.**

## Components deployed
1. **ETM Settings** (enabled manually in Setup → Territories → Territory Settings; API settings deploy `0Afbm00000tlzYDCAY` returned access error while ETM was off). Saved defaults match `force-app/main/default/settings/Territory2.settings-meta.xml`: Account `View and edit`, Opportunity `View`, Case `View`, Lead `Disabled`, `Run territory assignment rules during account inserts` checked.
2. **Territory Types (`3`):** `National` (priority 1), `State` (priority 2), `Segment` (priority 3).
3. **Territory Model (`1`):** `Ironbark_Australia` (*Ironbark Australia*).
4. **Territories (`8`):** `AU_National` → `NSW` (`NSW_Major_Accounts`, `NSW_Regional_and_Branch`), `VIC`, `QLD`, `WA`, `SA`.
5. **Account Assignment Rules (`5`):** `NSW_Accounts`, `VIC_Accounts`, `QLD_Accounts`, `WA_Accounts`, `SA_Accounts` (matching `Account.BillingState` abbreviation or full state name, associated with each state territory).

## Deploy evidence (30/12/2026, `salesforce-dev`)
- Initial `Territory2.settings-meta.xml` dry-run (`0Afbm00000tlzYDCAY`): failed (`You do not have the level of access required to deploy this component` while ETM was off).
- Initial `territory2Types` + `territory2Models` dry-run (`0Afbm00000tlO7GCAU`): failed 0/45 (`Not available for deploy for this organization` while ETM was off).
- After enabling Sales Territory (ETM) in Setup and saving least-privilege defaults:
  - **Dry-run (`0Afbm00000tmZv4CAE`):** **Succeeded (17/17 components, 6.19s)**.
  - **Live deploy (`0Afbm00000tmaBBCAY`):** **Succeeded (17/17 components, 5.44s)** — all 3 types, 1 model, 8 territories and 5 rules **Created**.

## Post-deploy next steps
- Newly deployed territory models start in **`Planning`** state. Verify the hierarchy and rule associations in **Setup → Territories → Territory Models**, then activate `Ironbark Australia` when ready.
- Optional verification query (run on `salesforce-dev`):
  ```bash
  sf data query -o ironbark -r csv -q "SELECT DeveloperName, State FROM Territory2Model" && \
  sf data query -o ironbark -r csv -q "SELECT DeveloperName, ParentTerritory2.DeveloperName, Territory2Type.DeveloperName FROM Territory2 ORDER BY DeveloperName"
  ```
- No Org IDs, Setup URLs, usernames, tokens or raw screenshots included.
