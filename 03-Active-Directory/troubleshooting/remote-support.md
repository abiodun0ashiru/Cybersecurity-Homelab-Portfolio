# Help desk ticket — Remote support authorization

**Verified December 16, 2026.** Step 12 evidence shows an initial remote logon authorization denial. The successful retest connected to `192.168.168.131` and returned `DESKTOP-2HB1KMT` from `hostname` and `corp\rdp-support` from `whoami`. The exact remediation was not captured.

See the [deployment validation log](../validation/deployment-validation.md) for the original results.

## Practice retest — December 16, 2026

The exercise tested removing and restoring `CORP\rdp-support` in the workstation's Remote Desktop Users group. Screenshots show the reproduced remote logon authorization denial and a successful RDP session at `192.168.168.131`. In the successful session, `whoami` returned `corp\rdp-support` and `hostname` returned `DESKTOP-2HB1KMT`.


## Screenshot evidence

![Remote Desktop rejected the account before authorization.](../screenshots/rdp-denied.jpg)

Remote Desktop rejected the account before authorization.

![The retest confirmed the workstation hostname and domain support account.](../screenshots/rdp-restored.jpg)

The retest confirmed the workstation hostname and domain support account.
