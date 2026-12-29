# Evidence handling guide

Store screenshots, exported records and other supporting material for the access review in this directory.

## Recommended structure

```text
evidence/
├── README.md
├── E-001-leaver-directory-account.png
├── E-002-vpn-account-status.png
├── E-003-vpn-session-record.png
└── E-004-role-matrix-comparison.png
```

Use finding-linked IDs such as `E-001`, `E-002`. Keep filenames short and descriptive.

## What to capture

For each finding, capture enough information for an independent reviewer to reproduce the observation:

- Source filename or system name.
- Employee ID or account identifier, where relevant.
- Relevant row, record, page or query result.
- Account status and session status as separate facts.
- Timestamp or review date when available.
- The relevant policy rule or role requirement.

## Evidence quality

- Prefer original exports or unaltered screenshots.
- Do not crop out context needed to interpret a record.
- If a screenshot is cropped for readability, retain the original as well.
- Do not edit values or annotate in a way that changes the meaning of the source.
- Use consistent timezone notation when recording timestamps.
- Link each evidence item to one or more finding IDs in the report.

## Privacy and security

- Never upload passwords, API keys, access tokens, session cookies, private keys or recovery codes.
- Redact personal contact details and unrelated personal information.
- Share only the minimum information needed to demonstrate the finding.
- Do not include real credentials in screenshots, CSV files or commit messages.

## Evidence register entry

Use this format in the report:

| Field | Example format |
|---|---|
| Evidence ID | E-001 |
| File | E-001-leaver-directory-account.png |
| Source | exports/directory_accounts.csv |
| Locator | Row 14 / account ID [masked] |
| Observation | Account status shown as enabled |
| Related finding | F-001 |
| Captured on | YYYY-MM-DD HH:MM UTC |

Replace example values with actual task evidence.