# Access Review — Submission Report

> **Review status:** Draft submission  
> **Repository:** `scyber739-rgb/torodo-task-2`  
> **Prepared for:** Reviewer assessment  
> **Review period / as-of date:** [Enter the date specified by the access policy]  
> **Prepared by:** [Your name]  
> **Submission date:** [YYYY-MM-DD]

---

## 1. Executive summary

This report documents an access review comparing the HR roster with directory accounts and the connected-system access records supplied for the task. The objective is to identify accounts that should no longer be active, access that does not align with approved roles, and other policy exceptions requiring remediation.

**Overall conclusion:** [Enter a concise conclusion supported by the completed evidence.]

**Key results:**

| Measure | Result |
|---|---:|
| Employees marked as left in HR | [ ] |
| Departed employees matched to directory records | [ ] |
| Departed employees with active accounts or access | [ ] |
| Additional access-control findings | [ ] |
| Critical / High / Medium / Low findings | [ ] / [ ] / [ ] / [ ] |
| Unmatched or ambiguous identities | [ ] |

Do not leave placeholder values in the final submitted report. If a category was not assessed, state “Not assessed” and explain why.

## 2. Scope and objectives

### In scope

- HR roster and employment status.
- Directory accounts and account status.
- VPN accounts and session records.
- Finance-system users.
- Booking-console users.
- Access policy, role matrix, service-account register and segregation-of-duties rules.
- Identity matching using the employee identifier and other approved attributes.

### Objectives

1. Identify employees recorded as having left.
2. Determine whether any departed employee retains an account or active access.
3. Check access assignments against the approved role requirements.
4. Identify privileged, shared, orphaned or otherwise questionable accounts where supported by the supplied records.
5. Document evidence, risk, and remediation actions.

### Out of scope

[State any systems, dates, populations or controls not included in the supplied task data.]

## 3. Criteria and methodology

The review must follow the supplied access policy. Record the exact policy version, effective date, review as-of date and required deprovisioning timeframe below.

| Criterion | Source | Applied rule |
|---|---|---|
| Review as-of date | `policy/ACCESS-POLICY.md` | [Enter exact date rule] |
| Leaver deprovisioning SLA | `policy/ACCESS-POLICY.md` | [Enter exact timeframe] |
| Role entitlement | `policy/role_matrix.csv` | [Describe comparison] |
| Service-account approval | `policy/service_accounts_register.csv` | [Describe comparison] |
| Segregation of duties | `policy/sod_rules.csv` | [Describe comparison] |

### Method

1. Filter the HR roster for the status value indicating that the employee has left.
2. Use the employee ID as the primary matching key when comparing HR records with directory records.
3. Check each matched identity against the relevant access exports.
4. Distinguish between an account existing, an account being enabled, and evidence of an active session. These are not interchangeable.
5. Compare assigned access with the supplied role matrix and policy rules.
6. Record exceptions in the findings register and link each finding to evidence.
7. Validate the completed output using the task-provided checker, if available.

## 4. Findings summary

Complete this section from the final findings register.

| Finding ID | Severity | System / area | Summary | Evidence reference | Status |
|---|---|---|---|---|---|
| [F-001] | [Critical/High/Medium/Low] | [System] | [Short factual description] | [Evidence ID] | [Open] |
| [F-002] | [Severity] | [System] | [Short factual description] | [Evidence ID] | [Open] |

### Priority observations

- **Critical:** [Describe only evidence-backed critical issues, or write “None identified”.]
- **High:** [Describe evidence-backed high issues, or write “None identified”.]
- **Medium:** [Describe evidence-backed medium issues, or write “None identified”.]
- **Low:** [Describe evidence-backed low issues, or write “None identified”.]

## 5. Detailed finding format

Use the following structure for every finding in `findings.csv` or the detailed findings section.

### [Finding ID] — [Short title]

- **Severity:** [Critical / High / Medium / Low]
- **Affected identity / account:** [Employee ID and account identifier; avoid unnecessary personal data]
- **System:** [System name]
- **Condition observed:** [What the source record actually shows]
- **Expected condition:** [Relevant policy or role requirement]
- **Evidence:** [Evidence ID, source filename, row / record / page, and timestamp if available]
- **Risk / impact:** [Practical consequence]
- **Recommendation:** [Specific corrective action]
- **Owner:** [Team / role]
- **Target date:** [Date]
- **Status:** [Open / In progress / Remediated / Accepted risk]

## 6. Evidence register

| Evidence ID | Filename / source | What it demonstrates | Finding(s) supported |
|---|---|---|---|
| [E-001] | [Filename] | [Description and row / page] | [F-001] |
| [E-002] | [Filename] | [Description and row / page] | [F-002] |

Evidence should be stored under `evidence/`. Follow `evidence/README.md` and redact secrets or unrelated personal information.

## 7. Remediation plan

| Priority | Action | Responsible team | Target date | Completion evidence |
|---|---|---|---|---|
| [High] | [Disable / remove / investigate access] | [Owner] | [Date] | [Ticket / log / screenshot] |
| [Medium] | [Correct role assignment] | [Owner] | [Date] | [Updated access record] |

For departed employees, confirm that account disablement or removal is completed within the timeframe required by the policy. Where a record is ambiguous, assign an investigation action rather than claiming the account is confirmed active.

## 8. Validation and quality checks

| Check | Result | Evidence |
|---|---|---|
| Required source files reviewed | [Pass / Fail / N/A] | [Reference] |
| Employee IDs used for identity matching | [Pass / Fail / N/A] | [Reference] |
| Each finding has supporting evidence | [Pass / Fail / N/A] | [Reference] |
| Severity and recommendation recorded | [Pass / Fail / N/A] | [Reference] |
| Duplicate / ambiguous identities reviewed | [Pass / Fail / N/A] | [Reference] |
| Official checker executed, if supplied | [Pass / Fail / N/A] | [Checker output path] |

**Checker output:** [Paste the exact summary or state that no checker was supplied. Do not invent a result.]

## 9. Limitations and assumptions

- [List missing, incomplete, stale or ambiguous source data.]
- [Identify systems or evidence not supplied.]
- [Explain any identity matches that could not be confirmed.]
- [State any assumptions separately from confirmed observations.]

## 10. Final conclusion

[Summarise whether the reviewed access appears to comply with the supplied policy, the most important outstanding risks, and whether remediation or further investigation is required. Base the conclusion only on the evidence included in this submission.]

## 11. Reviewer sign-off

| Role | Name | Decision / comments | Date |
|---|---|---|---|
| Prepared by | [Name] | [Submitted for review] | [Date] |
| Reviewer | [Name] | [Approve / Request changes / Reject] | [Date] |

---

**Submission note:** This report is a working template until all placeholders are completed and each stated result is supported by the task files and evidence.