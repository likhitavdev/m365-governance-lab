# Microsoft 365 Governance Lab

Hands-on data protection work in a Microsoft 365 tenant I set up myself: tuning a custom sensitive information type in Microsoft Purview, testing DLP policies in simulation and enforcement, and building SharePoint and Power Automate workflows.

**Scope:** a learning lab with one user, one tenant and fictional data only. It is not a production deployment.

## Start here

1. [`purview-custom-sit/`](purview-custom-sit/): I built a classifier for a fictional medical record number, measured precision and recall after each change, then added harder cases to find where it breaks. Full write-up: [PDF](Purview_Lab_Custom_SIT_Tuning_Harbor_MRN.pdf)
2. [`purview-dlp/`](purview-dlp/): I used that classifier in a two-rule policy that warns on 1 or 2 matches and blocks on 3 or more, tested it in simulation, then turned it on. Full write-up: [PDF](Purview_Lab_Two_Rule_DLP_Policy_Harbor_MRN.pdf)

## Contents

| Folder | What it covers |
|---|---|
| [`purview-custom-sit/`](purview-custom-sit/) | Custom sensitive information type: keywords, proximity and confidence levels, with precision and recall for each pass. |
| [`purview-dlp/`](purview-dlp/) | Three DLP policies (credit card, SSN and the custom medical record number) tested on Exchange email. |
| [`sharepoint-records-tracker/`](sharepoint-records-tracker/) | A SharePoint list with required fields, validation, an attachment and version history. |
| [`sharepoint-excel-import/`](sharepoint-excel-import/) | A 30-row Excel import, including finding and fixing a time zone error that shifted every date. |
| [`power-automate-approval/`](power-automate-approval/) | A budget approval flow on a SharePoint list, tested with approved and rejected requests. |

## Related project

[pii-guard](https://github.com/likhitavdev/pii_guard): a Python library that keeps PII out of LLM prompts (tokenize, call the model, restore).

## Next

- Reduce the classifier's two known errors: a help-desk false positive and missed roster numbers
- Compare the classifier with a matching detector in pii-guard on a larger labeled file
