# Task 2 — Quarterly User Access Review

This repository contains my notes and submission material for the quarterly user access review.

## Review approach

I followed the task in the order it was given:

1. Read `policy/ACCESS-POLICY.md` and identify the review date and the required timeframe for removing access after someone leaves.
2. Open `hr/hr_roster.csv` and filter the `status` column for `Left`.
3. Use each employee ID to check the person in `exports/directory_accounts.csv`.
4. Check the same identity in the other supplied system exports, including VPN, finance and booking-console records.
5. Compare access with the role matrix, service-account register and segregation-of-duties rules where those files are part of the task.
6. Record each issue with the person, system, problem and action, and keep a source reference so the reviewer can verify it.

## Source files to add

The task source files are intentionally not included in this repository setup. They can be added separately in their original form.

### Minimum files for the leaver-access check

- `policy/ACCESS-POLICY.md`
- `hr/hr_roster.csv`
- `exports/directory_accounts.csv`
- `exports/vpn_accounts.csv`
- `exports/vpn_sessions.csv`

### Additional files for the wider access review

- `hr/contractors.csv`
- `exports/finance_users.csv`
- `exports/booking_console_users.csv`
- `policy/role_matrix.csv`
- `policy/service_accounts_register.csv`
- `policy/sod_rules.csv`

Keep the original filenames and folder names. Do not edit source values.

## Findings format

The task result should be a clear table. Each row needs the following information:

| Field | What to record |
|---|---|
| Person | Employee name or employee ID |
| System | The affected system |
| Problem | The issue shown by the source record |
| Action | What should be disabled, removed, corrected or investigated |

Include the source filename and row or record reference as supporting evidence. An account being listed, an account being enabled and a user having an active session are separate facts.

## Evidence

Evidence should be clear enough for another person to check the same result. Keep the source filename, row or record reference and timestamp where available. Do not include passwords, tokens, session cookies, private keys or unrelated personal information.

See [evidence/README.md](evidence/README.md) for the evidence notes. The report format is in [ACCESS-REVIEW-SUBMISSION-REPORT.md](ACCESS-REVIEW-SUBMISSION-REPORT.md).

## Submission

The findings are presented as a public table or message link, with each row showing the person, system, problem and action. This repository provides the supporting report structure and evidence guidance.

The repository documentation is prepared. Findings and the final conclusion must be supported by the original task data; this README does not claim that accounts have been disabled or that the reviewer has approved the work.
