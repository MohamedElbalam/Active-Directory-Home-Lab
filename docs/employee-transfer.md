# BF-001 · Transfer an employee from HR to Finance

**Planned lab exercise · No tests run**

An employee moves to Finance. Keep the same account and read-only access to Public. Remove HR access. Management, IT, Sales and Operations should stay restricted.

## Permission design

Use one global group for each department and domain local groups for file permissions. The groups below are proposed names.

| Resource | Membership path | Intended access |
| --- | --- | --- |
| HR | GG_HR → DL_HR_Modify | Modify |
| Finance | GG_Finance → DL_Finance_Modify | Modify |
| Public | All five department groups → DL_Public_Read | Read only |
| Management | GG_Management → DL_Management_Modify | No access for this employee |

Both share and NTFS permissions must support the intended result. Department membership should be the only access change during the transfer.

## Test procedure

1. Prepare disposable files. Verify that a permitted account can reach each share, including the ones the employee should be denied.
2. Sign in as the same standard test employee used throughout the case. Record group membership and the seven baseline results in a private copy of the [test matrix](../tests/transfer-matrix.csv).
3. Sign out. Record the approved change, remove the HR membership and add Finance. Update the department record while preserving the account and folder permissions.
4. Sign in again. Check group membership, mapped drives and the seven direct file paths separately. Record the observed result and a sanitized evidence reference for each row.
5. Compare all 14 results with expectations. A missing path, unavailable server or network failure is inconclusive. Count a denial only when the resource is known to be available and the employee receives an access denial.

## If a check fails

If HR files remain accessible, pause the change. Review nested groups, stale sessions, share permissions and inherited NTFS rights. Reverse the membership change if needed, restore the approved prior state and repeat the affected tests. Keep the mismatch and its resolution in the report.

## Completion rule

Close the ticket only when all 14 observations match the approved access matrix. Document the separate offboarding exercise in its own ticket.
