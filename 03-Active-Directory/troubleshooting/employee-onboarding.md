# Help desk ticket — Finance employee onboarding

**Verified December 16, 2026.** Provision domain sign-in and Finance share access for the fictional hire `CORP\employee10`.

**Directory verification** Active Directory Users and Computers on DC01 listed Employee 10 in `GG-Finance`, which is nested in `DL-Finance-Modify`.

**Workstation verification** On WIN11-AD-LAB, `whoami` returned `corp\employee10`. File Explorer showed the `employee10-onboarding-test` text document on `\\dc01.corp.example.test\Finance`, validating the Finance access test.

## Workflow illustration

![Finance onboarding workflow showing how group membership grants access and how the workstation test verifies it.](../visuals/employee-onboarding.svg)

*Illustration reconstructed from the verified ticket results.*
