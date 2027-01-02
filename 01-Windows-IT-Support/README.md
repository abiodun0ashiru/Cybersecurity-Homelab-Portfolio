# Windows IT Support

**Status** In Progress

Windows VM and local-account practice in a VMware homelab.

## Evidence

[Windows workstation notes](documentation/windows-workstation-notes.md) · [VMware hardware evidence](../00-Homelab-Infrastructure/documentation/vmware-provisioning.md)

## Verified storage troubleshooting — HD-013

[Step 12.10 case study](../05-Help-Desk-Ticketing/case-studies/HD-013-insufficient-disk-space.md) shows Windows Disk Management, VHDX attachment and drive-letter diagnosis, guarded low-space reproduction, exact-path cleanup (448.06 MiB recovered), successful transfer and SHA-256 integrity. Confirmed endpoint service health and detached the disposable test image. [PowerShell recovery evidence](../05-Help-Desk-Ticketing/screenshots/220k-hd013-safe-cleanup.webp).

## Next exercises

Record baseline identity, disk space, and service state. Practice local account resets and disablement, NTFS and share access, Windows Update, app crashes, performance, and file restoration; build on the verified disk-cleanup case. Capture before-and-after validation.
