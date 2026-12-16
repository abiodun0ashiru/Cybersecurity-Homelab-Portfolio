# Help Desk Ticketing

**Status** In Progress

Simulated ticket triage and closure in a VMware homelab.

## Verified Active Directory cases

| Ticket | Case | Verified outcome |
|---|---|---|
| HD-001 | [Password reset](../03-Active-Directory/troubleshooting/password-reset.md) | Employee signed in after changing the temporary password. |
| HD-002 | [Account lockout](../03-Active-Directory/troubleshooting/account-lockout.md) | Confirmed lockout and restored sign-in. |
| HD-003 | [Finance share access](../03-Active-Directory/troubleshooting/access-denied.md) | Verified denial, temporary access, and revocation. |
| HD-004 | [Domain controller discovery](../03-Active-Directory/troubleshooting/domain-login-failure.md) | Restored discovery by correcting workstation DNS. |
| HD-008 | [Group Policy scope](../03-Active-Directory/troubleshooting/group-policy-scope.md) | Restored three GPOs by returning the workstation to its OU. |
| AD-ONBOARD | [Employee onboarding](../03-Active-Directory/troubleshooting/employee-onboarding.md) | Verified domain sign-in and Finance share access. |
| AD-OFFBOARD | [Employee offboarding](../03-Active-Directory/troubleshooting/employee-offboarding.md) | Removed Finance membership and verified sign-in denial. |
| AD-RDP | [Remote support authorization](../03-Active-Directory/troubleshooting/remote-support.md) | Reproduced authorization denial and verified a successful retest. |

## Additional scenarios

| Ticket | Scenario |
|---|---|
| HD-001 | Password reset |
| HD-002 | Locked employee account |
| HD-003 | Shared folder access denied |
| HD-004 | Incorrect DNS configuration |
| HD-005 | Windows Update issue |
| HD-006 | Windows service stopped |
| HD-007 | Low disk space |
| HD-008 | Group Policy not applying |
| HD-009 | Wazuh agent disconnected |
| HD-010 | Suspicious authentication alert |

[HD-009 lab case](case-studies/HD-009-wazuh-agent-disconnected.md). A simulated ticketing platform is planned.

## Next exercises

Set up GLPI or a local tracker. Record impact, urgency, priority, diagnostics, cause, resolution, validation, closure and evidence for each lab ticket. Publish a knowledge-base article for a repeatable fix.
