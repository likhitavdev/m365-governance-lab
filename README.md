# Microsoft 365 Governance Lab

Hands-on lab work in a self-provisioned Microsoft 365 tenant: data loss prevention with Microsoft Purview, and a records request tracker built on SharePoint Online.

**Scope and honesty note:** this is a learning lab. One user, one tenant I created myself, fictional data only. It is not a production deployment.

## Contents

| Folder | What it covers |
|---|---|
| [`purview-dlp/`](purview-dlp/) | Two DLP policies (credit card and SSN), tested with fictional data on Exchange email: block, simulation, notifications, alerts and activity log entries. |
| [`sharepoint-records-tracker/`](sharepoint-records-tracker/) | A SharePoint Online list with typed columns, required fields, controlled choices, validation, an attachment and versioning with an audit trail. |

## Why these two together

Purview policies protect content that lives in Exchange, SharePoint and OneDrive. The SharePoint site is where I build the system; Purview is how I govern what goes into it. The next step is applying DLP to the SharePoint site itself.

## Related project

[pii-guard](https://github.com/likhitavdev/pii_guard): a Python library that keeps PII out of LLM prompts (tokenize, call the model, restore).

## Planned

- Power Automate approval flow on the Requests list
- Document library with test files, then a DLP test on SharePoint
- Test migration of sample files with the SharePoint Migration Tool
