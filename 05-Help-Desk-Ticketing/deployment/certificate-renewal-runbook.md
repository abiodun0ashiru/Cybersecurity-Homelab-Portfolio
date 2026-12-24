# Certificate lifecycle management — offline renewal runbook

**Status (2026-12-24): In progress — Steps 1–6 of 15 verified.** This is a controlled early-renewal drill, not an actual expiration incident. No replacement certificate has yet been issued or deployed.

## Verified preparation

| Evidence | Outcome |
| --- | --- |
| [103-glpi-existing-certificate-inventory.webp](../screenshots/103-glpi-existing-certificate-inventory.webp) | GLPI01 UTC clock synchronized, NTP active; original server certificate issued by GLPI Homelab Root CA, expires 2027-12-22; serial, SHA-256 fingerprint, SAN, serverAuth and CA:FALSE shown. |
| [104-glpi-certificate-expiration-monitoring.webp](../screenshots/104-glpi-certificate-expiration-monitoring.webp) | 30-day and 90-day server certificate checks pass; root CA expires 2031-12-21 and passes the 366-day validity check. |
| [105-glpi-certificate-rollback-backup.webp](../screenshots/105-glpi-certificate-rollback-backup.webp) | Original certificate and server private key backed up and byte comparisons PASS; Apache SSL configuration copied; root-owned working/rollback directories mode 700 and backed-up key mode 600. |
| [106-glpi-new-server-key-and-csr.webp](../screenshots/106-glpi-new-server-key-and-csr.webp) | New RSA 3072-bit server key generated, mode 600 set, private-key validity and CSR self-signature verification succeed; subject glpi.corp.example.test. |
| [106a-glpi-csr-san-verification.webp](../screenshots/106a-glpi-csr-san-verification.webp) | CSR requested SAN DNS:glpi.corp.example.test and SHA256-with-RSA signature algorithm shown; visible values are public CSR material, not the private key. |
| [107-glpi-key-rotation-and-renewal-extensions.webp](../screenshots/107-glpi-key-rotation-and-renewal-extensions.webp) | Different SHA-256 public-key hashes establish key rotation; extension policy includes CA:FALSE, digitalSignature/keyEncipherment, serverAuth, DNS SAN, SKI and AKI. |
| [108a-glpi-signing-copy-path-precheck-redacted.webp](../screenshots/108a-glpi-signing-copy-path-precheck-redacted.webp) | Original detached CA VMDK path verified; staging directory exists and signing destination does not yet exist. Windows profile identifier redacted. |
| [108-glpi-signing-copy-integrity-redacted.webp](../screenshots/108-glpi-signing-copy-integrity-redacted.webp) | Temporary signing-copy VMDK exists; original and copy SHA-256 hashes match and explicit PASS appears. Windows profile identifier redacted. |

The initial PowerShell copy attempt failed because `Read-Host` stored a command rather than the file path; the staging directory also already existed. Resolved by assigning the original VMDK path directly via `Join-Path $env:USERPROFILE`, validating the source with `Test-Path -PathType Leaf`, reusing the existing directory with `New-Item -Force`, then checking the destination was absent before copying. Subsequent hashes matched. Error screenshots are not required to establish successful preparation.

## Monitoring and rollback policy (proposed)

- Check server certificate validity weekly; begin renewal planning at 90 days, prioritize within 30 days, escalate within 7 days.
- Original certificate expires 2027-12-22; root CA expires 2031-12-21. Root CA has sufficient validity for a proposed 365-day leaf certificate.
- Stage the new key and CSR in `/root/glpi-cert-renewal-01` (mode 700); hold prior server certificate/key and Apache SSL configuration in `rollback/` (mode 700, key mode 600).
- Do not expose private key material, credentials or passphrases. Do not copy the root signing key onto the online filesystem.

## Remaining execution gates — NOT yet verified

| Step | Planned action and acceptance evidence |
| --- | --- |
| 7 | Shut down GLPI01, disconnect both virtual NICs, disable shared folders if configured, attach only the verified single-file 2 GB signing-test VMDK; record its actual backing filename. Keep original and external backup offline. |
| 8 | Use VMware console; verify network isolation and disk identity, open LUKS mapping read-only, mount ext4 read-only/no journal replay, verify status. |
| 9 | Compare CA public fingerprints and verify self-signature. Sign verified CSR directly from encrypted vault using explicit unique random serial and staged extensions, validate chain, hostname, server purpose and key match. |
| 10 | Unmount and close the LUKS mapping, verify known online CA key path absent, shut down and detach signing copy before reconnecting NICs. |
| 11 | Verify replacement pair and existing Apache paths; install certificate mode 644 and key mode 600; configtest and restart Apache; verify Apache and MariaDB active. |
| 12 | Verify live TLS chain, hostname, serial and fingerprint match staged replacement; CA-validated HTTPS returns 200. |
| 13 | If original pair remains valid, restore both files and restart; verify original live fingerprint and HTTPS 200; redeploy replacement and repeat checks. Stop on any failure. |
| 14 | Validate Windows DNS, HTTPS 443, database port 3306 inaccessible, HTTP redirect and secure authenticated dashboard with replacement certificate. |
| 15 | Verify signing copy detached, explicitly delete only the temporary VMDK and test absence. Preserve original and independent backup; retain old server pair for defined rollback window. |

This workflow uses a temporarily isolated GLPI01 for lab signing, not a dedicated production offline signing system. The current hash comparison proves byte equality of the staged VMDK, not that it has been mounted or that the CA signing key has been used. No automatic expiration monitor or live replacement deployment is claimed.
