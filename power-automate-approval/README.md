# Power Automate: budget approval flow on a SharePoint list

Lab practice on a self-provisioned Microsoft 365 tenant. Fictional course data only.

## What it does
A user ticks a project in the Projects list and runs the flow. The flow reads the item, sends a budget approval request, and on approval sets the item's Status to In Progress. A rejected request leaves the item unchanged.

Steps: For a selected item (SharePoint) > Get item > Start and wait for an approval > Condition (Outcome equals Approve) > Update item (True branch only).

## Findings
- The "For a selected item" trigger returns only the item ID and URL, not the column values. A Get item step is needed to read Title and Budget.
- The Status choice list had both "Not started" and "Not Started" from manual entry. Removed the duplicate so Status checks match every item.
- Update item exposes every column. Unused fields were removed from the card so the update does not overwrite them.
- The flow checker warned that the Dataverse database for approvals was not provisioned yet. It saved with the warning, and the first approval arrived after a short delay.

## Test results
| Run | Item | Response | Result |
|---|---|---|---|
| 07:06 PM | Quarterly Budget Review | Approved | Succeeded |
| 07:07 PM | Quarterly Budget Review | Approved | Succeeded; Status changed to In Progress |
| 07:17 PM | Employee Training Schedule | Rejected | Succeeded; Status unchanged |

## Evidence
Screenshots are in `evidence/`, numbered in build order.
