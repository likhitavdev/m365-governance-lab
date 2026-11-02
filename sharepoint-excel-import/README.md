# SharePoint: Excel import and date shift

Lab practice on a self-provisioned Microsoft 365 tenant. Fictional course data only.

## What this covers
- Importing a 30-row Excel table into a new SharePoint list (Projects)
- Correcting the column types the importer guessed (Title, Choice, Date and time, Currency, Multiple lines of text)
- Finding and fixing a date shift: every imported date was a day early

## Finding
The imported dates showed 12/31/2025 9:00 PM where the source says 1/1/2026. Turning off the time display did not help, so the stored values were wrong. The shift was a constant 3 hours, the Eastern/Pacific gap. Setting the site time zone to Eastern made the values match the source. The first 12 rows were compared row by row.

## Other checks
- All 30 rows imported (verified with Select all); last row matches the source.
- Status and Priority came in as Choice columns with empty choice lists. The stored values displayed, but the dropdowns were empty until the choices were entered by hand.

## Takeaways
- A list import needs the Excel data formatted as a table.
- Choice columns import as a type only; build the choice list yourself.
- Always compare source and target after an import. Display formatting does not repair wrong stored values.
- SharePoint stores date-times in UTC and shows them in the site's time zone.

## Evidence
Screenshots are in `evidence/`, numbered in the order they happened.
