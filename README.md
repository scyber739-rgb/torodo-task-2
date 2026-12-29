# Access Review — Task 2

This repository is the submission workspace for the access review task.

## Purpose

The review checks whether user and service accounts remain appropriate when compared with the HR roster, directory exports, VPN records, finance and booking-console access, and the organisation's access policies.

**The source task files and supporting exports are intentionally not included in this initial repository setup.** The task owner will upload those files separately.

## Submission contents

| Path | Purpose |
|---|---|
| `ACCESS-REVIEW-SUBMISSION-REPORT.md` | Main report for reviewer assessment |
| `evidence/README.md` | Evidence naming, capture and handling guidance |
| `findings.csv` | Add the completed findings register |
| `identity_map.csv` | Add the completed identity mapping, if required |
| `exports/` | Add task-provided exports when ready |
| `hr/` | Add HR source files when ready |
| `policy/` | Add policy and role reference files when ready |
| `validation/` | Add checker output or validation evidence |

## Review approach

1. Read the access policy and identify the review date and required deprovisioning timeframe.
2. Identify people whose HR status indicates they have left.
3. Match those people using the employee identifier across the directory and connected-system exports.
4. Check whether departed users retain active accounts, access, or sessions.
5. Review role alignment, privileged access, service accounts and segregation-of-duties concerns against the supplied policy.
6. Record each finding with evidence, impact, and a practical remediation recommendation.
7. Run the supplied validation/checker, where available, and preserve its output.

## Evidence expectations

- Use the original source filename and relevant row, record, or page reference.
- Capture the relevant state clearly; include timestamps where the source provides them.
- Redact passwords, tokens, session secrets, personal contact details and unrelated personal data.
- Do not modify source exports to make evidence appear different.
- Keep evidence filenames consistent with finding IDs, for example `F-001-directory-account.png`.

## Status

Repository scaffold created. Task source files, detailed evidence and final sign-off are to be supplied by the task owner.

## Disclaimer

This repository is a review submission workspace. Findings must be supported by the task's source data and policy. Do not treat an unverified assumption as a confirmed access-control failure.
