# Help desk ticket — Finance share access denied

**Verified December 16, 2026.** Simulate temporary Finance access for `CORP\employee04` using `GG-Finance` membership.

1. The workstation initially denied access to `\\dc01.corp.example.test\Finance`.
2. The access retest showed `whoami` returning `corp\employee04` and `employee04-access-retest` on the Finance share.
3. The final retest showed the share denying access again with the `C:\Users\employee04` command prompt visible.


## Simulated ticket details

**Impact and priority.** One employee could not open the Finance share for a temporary assignment. Normal priority for this lab scenario.

**Closure message.** Your approved temporary Finance access was granted and tested. After the assignment, I removed the access and verified that the folder was restricted again.

## Screenshot evidence

![Initial Finance share permission denial.](../screenshots/finance-denied.jpg)

Initial Finance share permission denial.

![Employee 04 created a test file after access was granted.](../screenshots/finance-allowed.jpg)

Employee 04 created a test file after access was granted.

![The share denied access again after the temporary grant was removed.](../screenshots/finance-revoked.jpg)

The share denied access again after the temporary grant was removed.
