# SharePoint Records Request Tracker

A small request tracker built on SharePoint Online in a self-provisioned Microsoft 365 lab tenant, to learn the data model (sites, lists, columns, validation, attachments, versioning). Fictional data only.

## Design

Site: *Records Request Lab* (private team site). List: *Requests*.

| Column | Type and settings | Reason |
|---|---|---|
| Request Title (built-in Title) | Single line of text, required | Short summary of the request |
| Requester | Person (single user, no groups), required | One requester per request |
| Request Type | Choice: Public Records, Personnel, Legal Hold, Other. Required, no manual values | Controlled list so filters and reports do not break on spelling variants |
| Received Date | Date only, required. Validation: `=[Received Date]<=TODAY()` | Blocks future dates |
| Status | Choice: New, In Review, Approved, Closed. Required, default New | Defined stages |
| Notes | Multiple lines of text, plain text, optional | Free text separate from structured fields |

`RequestType` and `ReceivedDate` were created without spaces and renamed afterward, so the internal names stay clean while the display names read normally. Internal names are what Power Automate, PowerShell and migration mappings use.

![Columns](evidence/01-list-columns.png)
![Request Type settings](evidence/02-request-type-column-settings.png)

## Tests

**Validation:** a future Received Date was rejected on save with "Received Date cannot be in the future." Validation runs when an item is saved, so the test item created before the rule existed was not checked retroactively.

![Validation](evidence/03-validation-blocks-future-date.png)

**Record and attachment:** one test record with a harmless attached file. The list view shows Received Date as 11/3/2026, the value from before the validation rule existed. It was corrected afterward (see version history).

![List](evidence/04-list-view-test-record.png)
![Item with attachment](evidence/05-item-with-attachment.png)

**Versioning:** on, keeping the last 50 versions. Content approval left off. Editing Status twice and fixing the date produced five versions, each with time, editor and the field that changed.

![Versioning settings](evidence/06-versioning-settings.png)
![Version history](evidence/07-version-history.png)

## Design trade-offs I worked through

- Choice column versus free text for Status and Request Type.
- Display name versus internal name of a column.
- List attachments versus a document library (attachments cannot carry metadata and sit awkwardly with compliance tooling).
- Content approval versus a workflow.

## Not covered yet

Permissions and sharing (single-user tenant), Power Automate approval flow, Power Apps form, document library, and a test migration with the SharePoint Migration Tool.
