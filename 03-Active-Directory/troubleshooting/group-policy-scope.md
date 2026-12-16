# Help desk ticket — Missing workstation Group Policy

**Verified December 16, 2026.** After moving `DESKTOP-2HB1KMT` to `CN=Computers`, the workstation policy report listed only Default Domain Policy. Moving the computer object back to `OU=Workstations` and refreshing computer policy restored the Inactivity Lock, Hide Last Sign-in, and Logon Auditing GPOs in the applied list. Both reports identified DC01 as the policy source.


## Screenshot evidence

![Only Default Domain Policy applied in the Computers container.](../screenshots/gpo-out-of-scope.jpg)

Only Default Domain Policy applied in the Computers container.

![All three workstation policies applied again in the Workstations OU.](../screenshots/gpo-restored.jpg)

All three workstation policies applied again in the Workstations OU.
