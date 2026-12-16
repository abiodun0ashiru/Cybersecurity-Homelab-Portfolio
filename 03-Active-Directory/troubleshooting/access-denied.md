# Help desk ticket — Finance share access denied

**Verified December 16, 2026.** Simulate temporary Finance access for `CORP\employee04` using `GG-Finance` membership.

1. The workstation initially denied access to `\\dc01.corp.example.test\Finance`.
2. The access retest showed `whoami` returning `corp\employee04` and `employee04-access-retest` on the Finance share.
3. The final retest showed the share denying access again with the `C:\Users\employee04` command prompt visible.
