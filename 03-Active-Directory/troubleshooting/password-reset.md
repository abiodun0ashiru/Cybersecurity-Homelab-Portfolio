# Help desk ticket — Password reset

**Status** Resolved on December 16, 2026.

**Request** Restore access for the fictional domain account `CORP\employee02`.

**Action** Reset the account password in Active Directory Users and Computers on DC01 and required a password change at next logon.

**Verification** On WIN11-AD-LAB, Windows displayed “Your password has been changed.” After the desktop loaded, `whoami` returned `corp\employee02`, confirming the employee reached their domain session.

## Workflow illustration

![Password reset workflow from the DC01 reset through the verified workstation sign-in.](../visuals/password-reset.svg)

*Illustration reconstructed from the verified ticket results.*
