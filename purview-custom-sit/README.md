# Purview: tuning a custom sensitive information type (Harbor MRN)

Lab practice on a self-provisioned Microsoft 365 tenant. Fictional data only; not a production deployment.

## What this covers
- Building a custom sensitive information type (SIT) for a fictional 8-digit medical record number
- Measuring false positives and missed detections on a labeled test file (`mrn_test.txt`) after each change
- Using supporting keywords, confidence levels and a proximity window to tune detection

## Final design
| Pattern | Confidence | Primary element | Supporting element | Proximity |
|---|---|---|---|---|
| 1 | Low | 8 digits (Word match) | none | n/a |
| 2 | High | 8 digits (Word match) | keywords: MRN, medical record number, patient ID | 30 characters |

Recommended confidence level: High.

## Findings
- A bare 8-digit pattern matched every real MRN and every decoy (order, invoice, tracking and reference numbers): 3 real out of 7 matches.
- Adding keyword evidence removed the decoys, but a 20-character window missed the "Medical record number" line, because the keyword is 21 characters long. A 30-character window fixed it.
- Proximity counts characters, not lines. In the first edge run a keyword on one line matched numbers on the line above it. Moving those numbers away from the keyword showed the expected miss at High.
- A keyword next to a non-MRN number (the help-desk ticket) is still a false positive at High.

## Test results
| Pass | Change | Precision | Recall |
|---|---|---|---|
| 1 | Bare pattern, Low | 43% (3 of 7) | 100% |
| 2 | Keyword, proximity 20, High | 100% (2 of 2) | 67% (2 of 3) |
| 3 | Keyword, proximity 30, High | 100% (3 of 3) | 100% |
| Final, High tier | Two patterns, extended 10-number file | 75% (3 of 4) | 60% (3 of 5) |
| Final, Low tier | Same file | 50% (5 of 10) | 100% |

Passes 1 to 3 used the original 7-number file; the final rows use the extended file, so they are not directly comparable. One small hand-built file: the figures describe this file only.

## Takeaways
- Context (keywords near the number) carries most of the detection signal.
- The proximity window must fit the longest keyword and still exclude neighboring text.
- Stricter confidence lowers false positives and raises misses; the policy decides which tier to enforce on.

## Evidence
Screenshots are in `evidence/`, numbered in the order they happened.
