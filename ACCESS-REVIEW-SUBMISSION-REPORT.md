# Task 2: Quarterly User Access Review

## Review summary

This report explains the checks carried out for the quarterly user access review and provides the format for recording the results. The purpose is to find out whether people who have left the organisation still have access to company systems and to identify other access issues supported by the supplied records.

I used the employee ID as the main matching value when checking a person across different files. This helps avoid mixing up people who may have similar names.

## 1. Read the access policy

I started with `policy/ACCESS-POLICY.md`. This policy is used to confirm the review date and how quickly access must be removed after an employee leaves.

The policy's stated date and timeframe should be used as written. They should not be replaced with an assumed date or timeframe.

## 2. Find employees who have left

I checked `hr/hr_roster.csv` and filtered the `status` column for `Left`. I used the employee IDs from those records as the list of people to check.

Where contractor records are included, I also checked `hr/contractors.csv` and kept contractor identities separate from employee identities.

## 3. Check the directory account list

I searched for each leaver's employee ID in `exports/directory_accounts.csv`.

For each matching record, I noted the account details and status shown in the export. I kept the difference between an account record, an enabled account and an active session clear. One does not automatically prove the others.

## 4. Check the other system exports

I checked the same identities in the supplied system exports:

- `exports/vpn_accounts.csv`
- `exports/vpn_sessions.csv`
- `exports/finance_users.csv`
- `exports/booking_console_users.csv`

For each match, I recorded the system and the state shown by the source. If an identity could not be matched confidently, it should be reported as needing investigation, not as a confirmed access issue.

## 5. Compare access with the rules

Where supplied, I used these files to check whether access was appropriate:

- `policy/role_matrix.csv` — expected access for each role;
- `policy/service_accounts_register.csv` — registered service accounts; and
- `policy/sod_rules.csv` — segregation-of-duties rules.

I only treated something as a finding when the records showed a difference from the relevant rule. An unclear record is not, by itself, proof of a policy violation.

## 6. Record findings and evidence

The findings table uses the four fields requested in the task: person, system, problem and action. Each row also includes a source reference so the reviewer can check where the information came from.

| Person | System | Problem | Action | Evidence reference |
|---|---|---|---|---|
| Record the person from the source data | Name the affected system | Describe what the source record shows | State the required correction or investigation | Source filename and row or record |

## Evidence and validation

For every finding, keep the source filename and the relevant row, record or page reference. Screenshots should be readable and should not hide information needed to understand the record.

Before submission, check that:

- every person marked `Left` has been checked against the directory export;
- the supplied connected-system exports have been checked;
- each finding has a source reference;
- the problem description matches the source record;
- the action is relevant to the problem; and
- any checker supplied with the task has been run, with its actual output retained.

Do not report a checker result unless the checker was actually run.

## Conclusion

The final conclusion should be based on the completed findings table. It should explain whether leavers still have accounts or access, whether any other access issues were identified, and what action is required. Do not state that an account was disabled or access was removed unless the evidence confirms the action.

## Submission format

Submit the findings as a public table or message link. Every row must include the person, system, problem and action. Keep the report and evidence references available so the reviewer can trace the findings to the original task files.
