# Certificate lifecycle management — offline renewal runbook

**Status (2026-12-24): Complete — functional acceptance of Steps 1–15 verified.** Controlled early-renewal drill, not an actual expiration incident. Replacement certificate deployed, rollback tested, corrected redeployment and Windows trust verified. Evidence limitations are recorded below.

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
- Replacement certificate expires 2027-12-24; root CA expires 2031-12-21. Original certificate expires 2027-12-22 and is retained for the defined rollback window; review retention and securely retire old server key when no longer needed.
- Stage the new key and CSR in `/root/glpi-cert-renewal-01` (mode 700); hold prior server certificate/key and Apache SSL configuration in `rollback/` (mode 700, key mode 600).
- Do not expose private key material, credentials or passphrases. Do not copy the root signing key onto the online filesystem.

## Executed renewal gates (2026-12-24)

| Step | Outcome | Evidence |
| --- | --- | --- |
| 7 | NAT and host-only adapters disconnected; 2 GB single-file signing-test disk attached. | [109a-glpi-signing-nat-disconnected-redacted.webp](../screenshots/109a-glpi-signing-nat-disconnected-redacted.webp) · [109b-glpi-signing-hostonly-disconnected-redacted.webp](../screenshots/109b-glpi-signing-hostonly-disconnected-redacted.webp) · [109c-glpi-signing-disk-attached-redacted.webp](../screenshots/109c-glpi-signing-disk-attached-redacted.webp) |
| 8 | Both guest NICs down/no carrier, no non-loopback addresses or routes; LUKS2 and ext4 read-only. | [109d-glpi-signing-guest-network-isolation-redacted.webp](../screenshots/109d-glpi-signing-guest-network-isolation-redacted.webp) · [110-glpi-signing-vault-readonly.png](../screenshots/110-glpi-signing-vault-readonly.png) |
| 9 | CA public fingerprints and self-signature match; CSR verified and random serial recorded; issued leaf validates against existing root and matches new key. | [111a-glpi-signing-ca-identity-and-csr.png](../screenshots/111a-glpi-signing-ca-identity-and-csr.png) · [111b-glpi-issued-certificate-validation.png](../screenshots/111b-glpi-issued-certificate-validation.png) |
| 10 | Unmounted, LUKS closed, known online root signing-key path absent; disk subsequently absent from guest after detachment. | [112a-glpi-signing-vault-relocked.png](../screenshots/112a-glpi-signing-vault-relocked.png) · [112b-glpi-signing-disk-detached.webp](../screenshots/112b-glpi-signing-disk-detached.webp) |
| 11 | Installed replacement cert/key at configured Apache paths (644/600); syntax OK, Apache restarted, both services active. | [113-glpi-renewed-certificate-initial-deployment.webp](../screenshots/113-glpi-renewed-certificate-initial-deployment.webp) |
| 12 | Live replacement fingerprint, CA-validated HTTPS 200, TLS 1.2 and 1.3 success. | [114a-glpi-live-original-vs-replacement.webp](../screenshots/114a-glpi-live-original-vs-replacement.webp) · [114b-glpi-renewed-https-tls-protocols.webp](../screenshots/114b-glpi-renewed-https-tls-protocols.webp) |
| 13 | Restored original pair, restarted Apache, confirmed original fingerprint and HTTPS 200; corrected redeployment after missed restart and validated replacement live. | [115a-glpi-certificate-rollback-verified.webp](../screenshots/115a-glpi-certificate-rollback-verified.webp) · [115b-glpi-redeployment-stale-certificate-troubleshooting.webp](../screenshots/115b-glpi-redeployment-stale-certificate-troubleshooting.webp) · [115b-01-corrected-certificate-redeployment.webp](../screenshots/115b-01-corrected-certificate-redeployment.webp) · [115b-02-live-renewed-certificate-verification.webp](../screenshots/115b-02-live-renewed-certificate-verification.webp) |
| 14 | Windows DNS 192.168.168.30, TCP/443 accessible, TCP/3306 inaccessible, HTTP 301 to HTTPS; secure authenticated dashboard and replacement fingerprint verified. | [116a-post-renewal-network-validation.webp](../screenshots/116a-post-renewal-network-validation.webp) · [116b-post-renewal-secure-dashboard.webp](../screenshots/116b-post-renewal-secure-dashboard.webp) · [116c-renewed-certificate-browser-validation.webp](../screenshots/116c-renewed-certificate-browser-validation.webp) |
| 15 | Temporary signing VMDK explicitly removed; original remains present, with SHA-256 matching previously recorded source. | [117-glpi-signing-vmdk-cleanup-redacted.webp](../screenshots/117-glpi-signing-vmdk-cleanup-redacted.webp) |

## Certificate comparison

| Attribute | Original / rollback | Replacement (live) |
| --- | --- | --- |
| Subject | glpi.corp.example.test | glpi.corp.example.test |
| Issuer | GLPI Homelab Root CA | GLPI Homelab Root CA |
| Serial | 2A11250CF9513200CAADA593B59CF8854BD7EB8C | A865A70A4A7CE851CB4C1576F7066AFD |
| Valid from (UTC) | 2026-12-22 13:15:07 | 2026-12-24 07:24:06 |
| Valid until (UTC) | 2027-12-22 13:15:07 | 2027-12-24 07:24:06 |
| SHA-256 fingerprint | 6C:1B:B7:47:94:21:1B:0C:25:67:29:F2:CA:12:94:63:D5:D2:C9:CA:66:EA:4B:38:9F:2A:D7:6E:6B:68:64:C8 | 1A:17:17:23:5C:FC:A6:B5:A5:4B:C0:69:01:99:52:08:F7:1C:D8:4A:23:7B:D1:96:B9:BF:1E:67:72:C1:96:2A |

The Windows viewer shows 02:24:06 Eastern, corresponding to 07:24:06 UTC. Its certificate SHA-256 and new public-key hash match the server-side evidence.

## Troubleshooting case — stale certificate after rollback

**Symptom:** The final redeployment copied the replacement files, but the live TLS handshake still returned the original serial and fingerprint. HTTPS returned 200, so availability alone did not prove the renewal succeeded.

![Stale original certificate still served after replacement files copied](../screenshots/115b-glpi-redeployment-stale-certificate-troubleshooting.webp)
*The live endpoint retained the original certificate because Apache had not been restarted after the final file replacement.*

**Fix:** Reverified the replacement chain, installed both files at the configured paths, compared each with its staged source, ran `apache2ctl configtest && systemctl restart apache2`, and verified both services active.

![Corrected deployment and service restart](../screenshots/115b-01-corrected-certificate-redeployment.webp)
*Both byte comparisons pass; Apache configuration and service restart succeed.*

![Live renewed certificate and HTTPS 200](../screenshots/115b-02-live-renewed-certificate-verification.webp)
*Live serial, validity and SHA-256 fingerprint match the replacement after the restart; certificate-validated HTTPS returns 200.*

![Trusted renewed certificate in Edge](../screenshots/116c-renewed-certificate-browser-validation.webp)
*The authenticated Windows client sees the same replacement certificate, not the rollback certificate.*

**Lesson:** Verify the certificate served over a new TLS connection, not just the file on disk, service status or HTTP response code. Preserve a known-good rollback pair and repeat both local and client tests after every change.

## Evidence index — execution and closure

| Evidence | Observed outcome |
| --- | --- |
| [109a-glpi-signing-nat-disconnected-redacted.webp](../screenshots/109a-glpi-signing-nat-disconnected-redacted.webp) | VMware NAT adapter disconnected and connect-at-power-on unchecked; host path redacted. |
| [109b-glpi-signing-hostonly-disconnected-redacted.webp](../screenshots/109b-glpi-signing-hostonly-disconnected-redacted.webp) | VMware VMnet1 host-only adapter disconnected and connect-at-power-on unchecked; host path redacted. |
| [109c-glpi-signing-disk-attached-redacted.webp](../screenshots/109c-glpi-signing-disk-attached-redacted.webp) | Separate 2 GB thin single-file signing-test disk attached; host profile and CD/DVD path redacted. |
| [109d-glpi-signing-guest-network-isolation-redacted.webp](../screenshots/109d-glpi-signing-guest-network-isolation-redacted.webp) | Both guest NICs down/no carrier, only loopback addresses and empty IPv4/IPv6 route output; MAC addresses redacted. |
| [110-glpi-signing-vault-readonly.png](../screenshots/110-glpi-signing-vault-readonly.png) | LUKS2 mapping read-only; ext4 mounted ro,norecovery; CA directory mode 700 and key mode 600. |
| [111a-glpi-signing-ca-identity-and-csr.png](../screenshots/111a-glpi-signing-ca-identity-and-csr.png) | Root fingerprints match, CA self-signature validates, CSR self-signature OK and fresh random serial recorded. |
| [111b-glpi-issued-certificate-validation.png](../screenshots/111b-glpi-issued-certificate-validation.png) | Replacement chain, TLS server purpose, hostname, SAN, CA:FALSE and matching new server public-key hashes verified. |
| [112a-glpi-signing-vault-relocked.png](../screenshots/112a-glpi-signing-vault-relocked.png) | Unmount and LUKS close verified; known online root CA key absent and not a symlink. |
| [112b-glpi-signing-disk-detached.webp](../screenshots/112b-glpi-signing-disk-detached.webp) | After detachment, separate disk absent, mapping inactive and known online CA signing key path remains absent. |
| [113-glpi-renewed-certificate-initial-deployment.webp](../screenshots/113-glpi-renewed-certificate-initial-deployment.webp) | Replacement pair installed with 644/600 permissions; Apache configtest OK, restart, Apache and MariaDB active. |
| [114a-glpi-live-original-vs-replacement.webp](../screenshots/114a-glpi-live-original-vs-replacement.webp) | Original and replacement fingerprint comparison; live Apache initially serves replacement. |
| [114b-glpi-renewed-https-tls-protocols.webp](../screenshots/114b-glpi-renewed-https-tls-protocols.webp) | CA-validated HTTP 200 via HTTPS and successful TLS 1.2/1.3 handshakes with hostname verification. |
| [115a-glpi-certificate-rollback-verified.webp](../screenshots/115a-glpi-certificate-rollback-verified.webp) | Original pair restored and Apache restarted; original live fingerprint and HTTPS 200 verified. |
| [115b-glpi-redeployment-stale-certificate-troubleshooting.webp](../screenshots/115b-glpi-redeployment-stale-certificate-troubleshooting.webp) | Failed final redeployment: replacement files installed but restart omitted; live certificate remains original despite HTTPS 200. |
| [115b-01-corrected-certificate-redeployment.webp](../screenshots/115b-01-corrected-certificate-redeployment.webp) | Replacement pair byte comparisons PASS, configtest and Apache restart performed, both services active, expected replacement fingerprint shown. |
| [115b-02-live-renewed-certificate-verification.webp](../screenshots/115b-02-live-renewed-certificate-verification.webp) | After corrective restart, live replacement serial and SHA-256 fingerprint match; CA-validated HTTPS returns 200. |
| [116a-post-renewal-network-validation.webp](../screenshots/116a-post-renewal-network-validation.webp) | Windows DNS resolves GLPI01; TCP/443 succeeds, TCP/3306 fails, HTTP 301 redirects to HTTPS. |
| [116b-post-renewal-secure-dashboard.webp](../screenshots/116b-post-renewal-secure-dashboard.webp) | Authenticated Edge InPrivate GLPI dashboard shows secure connection after corrected renewal. |
| [116c-renewed-certificate-browser-validation.webp](../screenshots/116c-renewed-certificate-browser-validation.webp) | Windows certificate viewer shows same root issuer, Dec 24 2026–2027 validity and matching replacement certificate and public-key fingerprints. |
| [117-glpi-signing-vmdk-cleanup-redacted.webp](../screenshots/117-glpi-signing-vmdk-cleanup-redacted.webp) | Temporary signing VMDK explicitly deleted; original VMDK present and SHA-256 unchanged from precheck; host profile identifiers redacted. |

## Scope and limits

- This is an isolated lab signing exercise using GLPI01, not a dedicated production offline CA. The actual signing command was not captured; the isolated read-only vault, verified CSR/serial, issued certificate trust chain and key-match screenshots establish the functional outcome. Shared-folder settings and physical disconnection of the independent backup during this signing session are not separately evidenced; earlier independent recovery controls remain documented separately.
- Source VMDK hash before and after the exercise: `66FA9AD4F80715423CBE2004D3B05C1643AAFACF292C4559648E6CD78503DAEF`. The cleanup check proves logical file absence and original preservation, not forensic erasure or proof of absence of every possible copy/snapshot. The known online CA key path is absent; no claim of a full filesystem forensic search during renewal.
- Manual expiry checks were performed; recurring automated expiry alerting is not yet deployed. TCP/3306 failure is consistent with the existing loopback binding and is not proof of UFW enforcement.
- Next: Linux firewall hardening (UFW), followed by application least-privilege and ITSM workflow configuration. No live ticket processing is claimed.
