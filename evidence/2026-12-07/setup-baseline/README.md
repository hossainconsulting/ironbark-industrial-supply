# Ironbark Opportunity setup baseline

Recorded: 7 December 2026, Australia/Sydney. Guided session began on 6 December and continued across midnight on 7 December; individual screenshot timestamps were not independently audited.
Target: fictional Ironbark Industrial Supply Salesforce Developer Edition, alias `ironbark`.
Repository baseline: `2e4b2570a6114e6ba542deede3b6f64d0ddd1f92`.
Requirement: Hemayet requested a committed, pushed baseline evidence record and draft PR.

## Evidence method

Codex visually reviewed screenshots supplied by Hemayet, who operated Salesforce and the CLI on salesforce-dev. This is a sanitised transcription, not a direct org/API inspection, fresh screen capture by Codex or metadata export. UI actions have no recorded exit status. The current task changes documentation only.

The terminal screenshot shows one returned row, Ironbark Industrial Supply and Developer Edition, followed by Querying Data... done, for:

```sh
sf data query --target-org ironbark --query "SELECT Name, OrganizationType FROM Organization"
```

A subsequent screenshot shows the Sales app on Ironbark's domain after the guided org-open step. Seller Home's scoped zero totals do not establish an empty org or absence of sample data.

## Organisation baseline

Company Information shows Ironbark Industrial Supply, Developer Edition, Australia, English (Australia) default locale, English default language, Australia/Sydney default time zone, English (Australia) - AUD currency locale, July fiscal-year start and multiple currencies unchecked.

The observed AUD currency locale supersedes the README's historical August statement that currency locale remained USD. No currency change was made in this inspection, and the date or actor of the prior change is not established. The historical 13-account sample-data finding was not rechecked, and no purge was run or authorised by this record.

## Opportunity fields and stages

Fields & Relationships shows Account Name (`AccountId`, Lookup(Account)), Amount (Currency(16,2)), Close Date (Date), Contract (Lookup(Contract)), Current Generator(s) (`CurrentGenerators__c`, Text(100)), Delivery/Installation Status (`DeliveryInstallationStatus__c`, Picklist), Description (Long Text Area), Expected Revenue (Currency(16,2)), Forecast Category (`ForecastCategoryName`, Picklist), Lead Source and Main Competitor(s). This is a partial visible inventory, not proof of project-specific implementation.

Stage (`StageName`, Picklist) shows 10 active values and 0 inactive values:

| Stage / API name | Type | Probability | Forecast category |
| --- | --- | --- | --- |
| Prospecting | Open | 10% | Pipeline |
| Qualification | Open | 10% | Pipeline |
| Needs Analysis | Open | 20% | Pipeline |
| Value Proposition | Open | 50% | Pipeline |
| Id. Decision Makers | Open | 60% | Pipeline |
| Perception Analysis | Open | 70% | Pipeline |
| Proposal/Price Quote | Open | 75% | Pipeline |
| Negotiation/Review | Open | 90% | Pipeline |
| Closed Won | Closed/Won | 100% | Closed |
| Closed Lost | Closed/Lost | 0% | Omitted |

The Stage detail page showed no field dependencies and no validation rules in its displayed sections. Separately, Opportunity Validation Rules showed 0 items. Opportunity Record Types showed 0 items. Setup > Sales Processes displayed No Sales Process specified. These observations do not establish the absence of other automation, platform constraints or a usable standard sales lifecycle.

## Layout baseline

Four layouts are listed: Opportunity (Marketing) Layout, Opportunity (Sales) Layout, Opportunity (Support) Layout and Opportunity Layout. The assignment table shows the custom Marketing, Sales and Support profiles using corresponding layouts and System Administrator using Opportunity Layout. No current-user profile assignment was separately verified.

Opportunity Layout shows Opportunity Information fields including Opportunity Owner, Private, Opportunity Name, Account Name, Type, Lead Source, Amount, Expected Revenue, Close Date, Next Step, Stage, Probability and Primary Campaign Source. Additional Information shows Order Number, Current Generator(s), Tracking Number, Main Competitor(s) and Delivery/Installation Status. System Information, Description Information, a Delivery Status custom link and mobile cards are visible.

Visible related lists include Products, Open Activities, Activity History, Notes & Attachments, Contact Roles, Partners and Competitors. Displayed sample text, dates, amounts, probabilities, names and contact details are layout-editor placeholders, not saved records or evidence of data quality. No inference is made from sample values such as the displayed probability.

The user was guided to Cancel without saving. The final supplied screenshot shows a return to the four-layout list with the displayed modification dates still in August. No save or layout change was observed; this is not an independent metadata-diff verification. Lightning Record Pages was the proposed next inspection, but no result was supplied.

## Scope, validation and remaining work

No settings, stages, sales processes, record types, validation rules, layouts, automation or records were created or changed in this guided inspection. No deployment, data purge, seed script, Apex test, functional test, access test or forecasting acceptance test was run. Metadata parity and current sample-data count remain unverified. The ten-sprint scope remains planned work, not completed consulting delivery.

Raw screenshots are excluded because they include account identifiers and unrelated desktop content. The transcription excludes usernames, emails, org/record IDs and authentication information. No new secrets or personal/customer data are included. Historical repository records are preserved.

Hemayet authorised this documentation task in chat. The session's earlier Claude-idle confirmation is the coordination source; no live monitoring or changes to Claude work are claimed.

Documentation validation: reviewed statements against supplied screenshots and existing history, checked relative evidence links locally and passed `git diff --cached --check` before commit. Supporting files are this note, the dated build-log entry and the README correction. No raw screenshot or metadata supporting file is claimed.

Next guided step: inspect Opportunity > Lightning Record Pages. Establish the fictional sales team's discovery requirements before proposing stage/process changes, as required by the project brief. Any implementation needs its scoped approval and appropriate validation.
