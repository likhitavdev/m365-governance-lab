# Purview DLP Lab

Three Microsoft Purview DLP policies built and tested in a self-provisioned Microsoft 365 lab tenant. All test data is fictional.

## Policies

| Policy | Mode | Rule | Action |
|---|---|---|---|
| `Lab-Credit Cards External Block` | On (enforcing) | Content contains *Credit Card Number* (high confidence, minimum 1 instance) **and** is shared with people outside the organization | Block, with policy tip and user notification |
| `Lab - SSN Notify and Override` | In simulation with notifications | `SSN - external notify and override`: content contains *U.S. Social Security Number* **and** external recipient | Notify user, generate alert and incident report. A block action is configured but not enforced in simulation. |
| `Harbor MRN Protection` | Tested in simulation, then On (enforcing) | **Rule A:** 1 to 2 *Harbor MRN* matches at high confidence **and** external recipient. **Rule B:** 3 or more | **A:** notify the sender and alert. **B:** notify, alert and block |

Harbor MRN is my own sensitive information type, built in [`purview-custom-sit/`](../purview-custom-sit/).

The card policy needs both conditions joined with AND. The portal requires the "shared outside the organization" condition for the *block only people outside your organization* action.

## Tests (Exchange email only)

### Credit card (enforcing)
Sent an email with seven fictional card numbers (Luhn-valid test numbers) to an external address from Outlook.
Result: Outlook showed the policy tip and blocked the send ("Send blocked"). The message stayed in Drafts. I did not see a matching Activity explorer entry for this test; the block happened at send time in Outlook.

![Send blocked](evidence/01-card-policy-send-blocked.png)

### SSN (simulation)
Sent an email with `ssn_test_numbers.txt` attached (six fictional SSNs) to the same external address.
Result: the email was delivered, as expected in simulation. Outlook then sent a policy-conflict notification and a rule-match report. The report showed the rule matched with Medium severity and **5 of the 6 SSNs detected** at high confidence. Activity explorer logged a *DLP rule matched* event, and a DLP alert was raised a couple of minutes later.

![Notification](evidence/03-ssn-notification-email.png)
![Rule report](evidence/04-ssn-rule-match-report.png)
![Detection details](evidence/05-ssn-detection-details.png)
![Activity explorer](evidence/06-activity-explorer-dlp-rule-matched.png)
![Conditions matched](evidence/07-activity-explorer-conditions.png)
![Alert](evidence/08-dlp-alert.png)

### Harbor MRN (simulation, then enforcing)
Six emails to an external address in simulation, then three of them again with the policy turned on.

| Test | Content | Simulation | Policy on |
|---|---|---|---|
| T1 / E1 | One MRN with a keyword | Rule A warning, delivered | Warned, delivered |
| T2 / E2 | Three MRNs with keywords | Rule B warning, delivered | **Blocked** |
| T3 | An order number | No match, correct | Not repeated |
| T4 | Help-desk ticket next to "MRN" | Rule A, **false positive** | Not repeated |
| T5 | Two roster MRNs, no keyword | No match, **missed** | Not repeated |
| T6 / E6 | `mrn_test.txt` attached (4 matches) | Rule B warning, delivered | **Blocked** |

The thresholds worked as designed, and the policy inherited the classifier's errors. T5 is the more serious one: two MRNs left with no warning, so no alert does not mean no leak.

Full write-up with all screenshots: [PDF](../Purview_Lab_Two_Rule_DLP_Policy_Harbor_MRN.pdf)

![Rule B tip](evidence/11-mrn-t2-rule-b-tip.png)
![False positive](evidence/14-mrn-t4-false-positive.png)
![Alerts](evidence/17-mrn-alerts.png)
![E2 blocked](evidence/18-mrn-e2-blocked.png)
![E6 send blocked](evidence/19-mrn-e6-send-blocked.png)

Policy list after renaming the card policy (November, before the Harbor MRN policy):

![Policies](evidence/02-policy-list.png)

## What I learned

- **Detection is stricter than the pattern.** My first card test file had four numbers and three failed the Luhn checksum, so they would not count as cards. One of six SSNs was also not matched, even in a valid format.
- **Conditions have to line up.** The block action required the external-sharing condition joined with AND.
- **Simulation mode still produces evidence.** Notification, report, log entry and alert all appear without blocking the email.
- **Logs lag.** Alerts and Activity explorer were empty for a while after the inbox reports arrived.
- **A policy is only as good as its classifier.** The help-desk false positive and the missed roster numbers both carried through to the policy.
- **Tip text can mislead in simulation.** The Rule B tip said the email was blocked, but it was delivered.
- **Renaming a policy triggers another sync.** Wait for it to finish before testing again.

## Not covered yet

- SharePoint, OneDrive and Teams were not tested.
- Switching the SSN policy to enforcing and testing the override flow.
- Sensitivity labels and retention labels.

## Test data

- [`test-data/credit_card_test_numbers.txt`](test-data/credit_card_test_numbers.txt): published card test numbers, not real cards.
- [`test-data/ssn_test_numbers.txt`](test-data/ssn_test_numbers.txt): invented SSNs for testing, not real people.
