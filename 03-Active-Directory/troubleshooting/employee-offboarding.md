# Help desk ticket — Employee offboarding

**Verified December 16, 2026.** Revoke the fictional employee `CORP\employee10`'s domain sign-in and Finance group access following the [onboarding exercise](employee-onboarding.md).

**Directory changes** Employee 10 was disabled, moved to the Disabled Accounts OU, and removed from `GG-Finance`. The group's membership showed only Employees 01–03 after the change.

**Workstation verification** A fresh sign-in attempt on WIN11-AD-LAB returned “Your account has been disabled.” This demonstrated that the offboarded account could no longer start a new workstation session.

## Workflow illustration

![Offboarding workflow showing account disablement, Finance group removal, and the verified sign-in denial.](../visuals/employee-offboarding.svg)

*Illustration reconstructed from the verified ticket results.*
