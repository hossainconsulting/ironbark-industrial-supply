# Ironbark Industrial Supply Engagement

> **This is a simulation, not client work.** Ironbark Industrial Supply Pty Ltd is a fictional company.
> This repository documents a self-directed Salesforce project built to develop
> and evidence implementation skills. No real customer data appears anywhere in it.

**Certification track:** Sales Cloud Consultant (Sales-Con-201)
**Salesforce org:** Developer Edition (CLI alias `ironbark`)
**Lab:** working copy maintained on `salesforce-dev` (Ubuntu 24.04 LTS, VirtualBox VM on my own hardware). `salesforce-dev` is my role name for the Ubuntu lab.
**Scope:** 10 sprints | discovery, sales process design, territory management, forecasting, quoting, lead-to-opportunity, Agentforce for Sales, data quality, adoption and enablement, executive dashboard

## The brief

A national industrial parts distributor with 140 reps across five states, running
forecasting out of spreadsheets, with no territory model, an opportunity stage set
nobody agrees on, and Agentforce licensed but never switched on.

The consulting brief is not "build features." It is to work out what the sales
organisation actually does before changing anything — which is the discipline
Sales-Con-201 tests, and the one that separates a consultant from an admin taking
orders.

## What's in here

| Folder | Contents |
|---|---|
| `force-app/` | Salesforce metadata, when committed; currently a placeholder where no configuration files are present. |
| `seed/` | Apex scripts that build the starting data, including its deliberate defects |
| `deliverables/` | The written work: design docs, SOPs, analyses, runbooks |
| `evidence/` | Before/after screenshots and test results per phase |

`deliverables/` contains the written project work. The `force-app/` placeholder
does not evidence implemented configuration; review dated deliverables and
verification records for the work actually completed.

## Progress

Baseline inspection observations are recorded in the [7 December evidence](evidence/2026-12-07/setup-baseline/README.md). No configuration changes or functional tests were performed. The ten-sprint implementation remains planned work.

Build log lives in `deliverables/build-log.md` — every change with its date,
reason, and the requirement it traces to.

## Org state

- [x] Org created and authenticated (`ironbark`, `00Dbm00000uRk89EAC`)
- [x] Locale corrected to Australian — the org provisioned as US despite the
      signup form. `Country: Australia`, `DefaultLocaleSidKey: en_AU`
- [x] **Currency locale observed as AUD, 6 December 2026.** Company Information in the supplied screenshot shows English (Australia) - AUD. This supersedes the earlier USD finding; the change date and actor were not established. See the [6-7 December baseline evidence](evidence/2026-12-07/setup-baseline/README.md).
- [x] Historical August finding: 13 Salesforce sample Accounts. Rechecked 20 December 2026: 0 Accounts and 0 Opportunities, so no purge is needed. See the [20 December evidence](evidence/2026-12-20/org-readiness/README.md).

---

Built by [Hemayet Hossain](https://github.com/hossainconsulting) · Sydney, Australia
Portfolio: [portfolio.hossainconsulting.com](https://portfolio.hossainconsulting.com)

## Verified Salesforce credentials

Hemayet Hossain holds four credentials verified through Salesforce's public credential record: Salesforce Certified Agentforce Specialist, Salesforce Certified Platform Administrator II, Salesforce Certified Platform App Builder, and Salesforce Certified Platform Administrator.

[View the public Salesforce credential record](https://trailhead.salesforce.com/en/credentials/certification-detail-print/?searchString=/EMytG9drkgo/H4/0tgVITa/sw2U8vhbkvkc3jqlaJgauY5cCr+PvNo4YAw1Ki9f) · [Review the Salesforce User Lifecycle SOP](https://github.com/hossainconsulting/salesforce-user-lifecycle-sop)


## AI contributor credit

**OpenAI Codex** is credited as an AI-assisted contributor (Chief of Engineer) for authorised
repository work under Hemayet Hossain's direction. This includes assistance
with documentation and repository maintenance; implementation or validation
contributions are recorded in the relevant commits and task evidence.

**Anthropic Claude Code** is also credited as an AI-assisted contributor (Chief of Staff) for
authorised repository work under Hemayet Hossain's direction, including coding,
writing and documentation. Commits it co-authored carry a
`Co-Authored-By: Claude` trailer.

**Grok Bot** is also credited as an AI-assisted contributor (Chief of Operations) for authorised
repository work under Hemayet Hossain's direction, including day-to-day operations,
schedules, outreach, site checks and reporting.

**Google Antigravity** is also credited as an AI-assisted contributor (Chief of Platform & Integration) for authorised repository work under Hemayet Hossain's direction, including cross-VM and MCP integrations, cloud platform orchestration, browser verification, and project-based Architect skills development.

Hemayet Hossain remains the project owner and decision-maker. These credits do
not represent separate GitHub accounts or collaborator invitations, and do
not change existing authorship, licensing or project completion claims.

---

## Connect

Built by **Hemayet Hossain**, Sydney, Australia. The portfolio links self-directed projects, dated evidence and credential records. Project status is documented separately from planned scope.

[Portfolio](https://portfolio.hossainconsulting.com/?utm_source=github&utm_medium=readme&utm_campaign=ironbark-industrial-supply) ·
[All links](https://portfolio.hossainconsulting.com/links) ·
[GitHub](https://github.com/hossainconsulting) ·
[LinkedIn](https://www.linkedin.com/company/hossain-consulting) ·
[Instagram](https://www.instagram.com/hossainconsulting/) ·
[Reddit (agency)](https://www.reddit.com/user/hossainconsulting/) ·
[Reddit (personal)](https://www.reddit.com/user/hemayetAI/)
