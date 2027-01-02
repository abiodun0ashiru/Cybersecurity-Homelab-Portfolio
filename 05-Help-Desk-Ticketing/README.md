# Project 2 — Help Desk Ticketing & IT Service Management (ITSM)

**Status:** In progress — GLPI01 VM provisioned and Ubuntu Server installed; OS, resources, initial network configuration, SSH and package currency and static host-only IPv4 verified (Steps 1.1–1.8); Step 1.9 network connectivity verified (workstation SSH, DC01/Wazuh reachability and outbound IP/DNS); package refresh retest completed without visible errors; application package candidates checked against GLPI 12 baseline requirements (Step 2.1); Apache installed and local HTTP verified (Step 2.2); PHP 8.5.4, required CLI extensions, Apache integration and local execution verified (Step 2.3); MariaDB 11.8.6 service and local SQL access verified (Step 2.4); MariaDB account and loopback baseline verified (Step 2.5); Apache, PHP and MariaDB post-reboot health verified (Step 2.6); Windows-to-Apache access and MariaDB network isolation verified (Step 2.7); GLPI database provisioning, local account authentication, negative authorization testing and schema/global grant scope verified (Step 3 complete); GLPI 12.0.3 archive integrity and extracted files/ownership verified (Step 4 complete); Apache virtual host, public-only root, configured client allowlist and Windows setup access verified (Step 5 complete); GLPI installation and initial administration verified (Steps 6.1–6.7): Super-Admin dashboard access, four default interactive accounts disabled, deactivated-account rejection, demonstration mode off, and 447 base tables in the glpi schema. Trusted HTTPS, HTTP redirection, offline certificate renewal, rollback and corrected redeployment are verified; UFW hardening and corrected scoped policy are verified; seven groups and 13 fictional accounts are provisioned, selected RBAC tests passed; 24 ITIL categories, four SLA tiers, four active creation rules and eight SLA deadline calculations verified across four controlled retests; three sampled category routes, one manual L1-to-L2 handoff and one accelerated automatic SLA breach escalation are verified; six verified VMware assets are registered with unique inventory numbers, OS names and support groups; ticket #22 is linked bidirectionally to WIN11-AD-LAB; eight prior AD incidents/requests are retrospectively documented and closed; separate ticket #33 verifies technician solution submission and requester approval/closure; Steps 12.1–12.10 documented: seven controlled technical incidents (#34–37, #40, #42 and #43), one Windows Update diagnostic case (#38), and Wazuh monitoring availability case (#39) closed by separate requesters; HD-010 restored trusted Wazuh HTTPS access; separate kernel soft lockup finding recorded (cause and lasting remediation unverified); separate Indexer startup timeout remediated within #39; Employee05 authentication recovery separately documented; HD-012 verified Windows/Wazuh failed and successful authentication and requester closure; separate actual remoted stale PID recovery restored agent telemetry; HD-013 isolated VHDX detachment, recovered 448.06 MiB, verified file integrity and requester closure; remaining scenario pending.  
**Environment:** VMware Workstation · Windows Server 2025 / Active Directory · Windows 11 · Linux · Wazuh.  
**Target roles:** Help Desk Technician · Service Desk Analyst · IT Support Specialist · Technical Support Engineer · Cybersecurity Support Engineer.

> **What this project demonstrates:** Translating technical troubleshooting into an auditable service desk workflow: intake → impact/urgency → assignment → investigation → resolution → end-user verification → closure → knowledge management. This is a **simulated enterprise lab**, not production employment.

## At a glance

| Dimension | Evidence / state |
| --- | --- |
| Existing infrastructure | Active Directory, workstation troubleshooting and Wazuh artifacts already documented elsewhere in this repository |
| Ticketing platform | GLPI 12.0.3 installed; Super-Admin UI reachable through trusted HTTPS; default interactive accounts disabled |
| Existing support work | Eight previously verified AD/support exercises linked below, plus the Wazuh monitoring availability case (post-reboot and fresh telemetry verified) |
| New ITSM deliverables | Ticket lifecycle, SLAs, escalation policy, inventory, knowledge base, reports and 18-ticket target |
| Progress | Steps through 12.10 documented; 17 of 18 planned cases recorded (8 retrospective, 7 controlled technical incidents, 1 diagnostic case, 1 Wazuh availability case), plus separate role-separated closure test and unplanned authentication troubleshooting. |

## Latest milestone — Technical incident execution (through Step 12.10, 2027-01-02)

[Full technical incident walkthroughs, diagnostics and audit evidence](tickets/step12-technical-incidents-runbook.md).

| Scenario | GLPI ticket | Documented result |
| --- | --- | --- |
| Network connectivity failure (12.2) | #34 / HD-003 | Alternate network route observed; full dual-adapter outage reproduced and TCP/443 restored |
| Workstation performance degradation (12.3) | #35 / HD-005 | PowerShell workload identified at 90.8% CPU; total CPU 100% during workload and 10% after |
| Printer not responding (12.4) | #36 / HD-006 | Stopped spooler diagnosed; original recovery and test PDF verified; supplemental print error captured |
| Application fails to launch (12.5) | #37 / HD-007 | Invalid shortcut target diagnosed; direct Notepad launch, shortcut repair and text-entry validation verified |
| Windows Update failure (12.6) | #38 / HD-008 | Controlled interruption; service recovered, scan successful, no persistent fault reproduced; later scan found one available update |
| Wazuh agent disconnected (12.7) | #39 / HD-009 | Manager and Indexer overrides verified after reboot; two agents Active and fresh Windows Application alert indexed |
| Untrusted TLS certificate (12.8) | #40 / HD-010 | Missing current-user trust anchor diagnosed; public CA hash verified and imported; trusted HTTPS and two active agents verified |
| Suspicious authentication activity (12.9) | #42 / HD-012 | Matched Windows 4625/4624 record IDs to Wazuh rules; separate remoted listener recovery; requester-approved closure |
| Insufficient disk space (12.10) | #43 / HD-013 | VHDX remounted; recovered 448.06 MiB, retried 64 MiB transfer, SHA-256 match; confirmed detachment and requester closure |

All nine linked to WIN11-HELPDESK and Closed after requester acceptance. Original December 28 ticket history for the earlier scenarios is distinct from later diagnostic captures; January 2 baseline confirms Spooler Running after the December 30 retest (no new print job verified). No operating SLA performance is claimed.

![High CPU diagnosis](screenshots/213d-hd005-high-cpu-process.webp)
*Controlled workload: Task Manager identifies PowerShell as the dominant CPU consumer.*

![Network connectivity restored](screenshots/212h-hd003-full-recovery-redacted.webp)
*Both adapters Up; TCP/443 connectivity verified after the supplemental outage.*

![Application shortcut root cause](screenshots/215c-hd007-shortcut-diagnostics.webp)
*PowerShell distinguishes an invalid shortcut from the legitimate executable; the repaired shortcut was functionally validated and the requester closed #37.*

![Windows Update verification](screenshots/216f-hd008-update-scan-recovery.webp)
*Independent scan succeeded (ResultCode 2); one available update detected, no installation verified.*

![Indexer startup timeout recovery](screenshots/217g-indexer-startup-success.webp)
*Persistent systemd override extends the Indexer startup deadline from 180 to 300 seconds; startup succeeded.*

![Fresh Windows alert correlation](screenshots/217o-hd009-wazuh-event-correlation-redacted.webp)
*Three Rule 60642 alerts match Windows Application Event 16384 timestamps; one follows the reboot. Failed-authentication test did not generate Event 4625.*

[HD-009 case study](case-studies/HD-009-wazuh-agent-disconnected.md) · [Standalone Indexer troubleshooting case](../06-Linux-Administration/troubleshooting/wazuh-indexer-startup/README.md)

![Restored trusted Wazuh dashboard](screenshots/218n-hd010-trusted-dashboard-redacted.webp)
*After verifying the public CA and importing it into the affected user's trust store, the dashboard opened over HTTPS and showed both agents active. Strict Windows curl revocation checks remain unavailable; see the case for the scoped diagnostic retest.*

[HD-010 TLS trust case study](case-studies/HD-010-untrusted-tls-certificate.md) · [Supplemental kernel soft lockup finding](../06-Linux-Administration/troubleshooting/wazuh-kernel-soft-lockup/README.md) — watchdog stall observed; later services active; cause and permanent remediation not established.

**Bonus troubleshooting:** [Employee05 authentication recovery](tickets/step12-technical-incidents-runbook.md#additional-troubleshooting--employee05-authentication-recovery) — verified account authorization, diagnosed a PHP null password-hash argument from application logs, and verified restored Self-Service login. Exact corrective action not independently confirmed.

![Matching Wazuh successful logon](screenshots/219i-hd012-wazuh-4624-redacted.webp)
*Record 100515 matches local Event 4624; earlier Event 4625 also correlated.*

[HD-012 case study](case-studies/HD-012-suspicious-authentication-activity.md) · [Actual stale PID recovery](../06-Linux-Administration/troubleshooting/wazuh-remoted-stale-pid/README.md) — manager restart restored remoted listener and fresh telemetry; origin and recurrence not established.

![HD-013 measured disk recovery](screenshots/220k-hd013-safe-cleanup.webp)
*32 MiB free increased to 480.06 MiB after exact-path cleanup; 416.06 MiB remained after the 64 MiB copy.*

[HD-013 case study and VHDX troubleshooting](case-studies/HD-013-insufficient-disk-space.md) · [SHA-256 comparison](screenshots/220m-hd013-sha256-match.webp) · [Requester-approved closure (annotated)](screenshots/220r-hd013-closed-ticket-annotated.webp). The post-capture numeric banner corrects placeholders without rewriting the GLPI record; individual technician actor-field discrepancy documented in case study.

## Prior milestone — Historical case import and requester-approved closure (2026-12-27)

- **Step 11 complete:** Eight Project 1 help desk scenarios from December 16 were documented retrospectively in GLPI on December 27: password reset, lockout, Finance share access, onboarding, DC discovery, Group Policy, Remote Desktop authorization and offboarding. All eight records are Closed; original technical evidence remains linked.
- **Controlled ticket #33 passed:** Employee 02 submitted an information request; Super-Admin classified and assigned it to L1 and the Help Desk Technician; the technician documented asset verification and submitted a solution, changing Processing (assigned) to Solved. Employee 02 explicitly approved it and GLPI recorded Solved → Closed under the requester account.
- [Case mapping, source evidence, limitations and closure audit](tickets/historical-incidents-runbook.md) · [Ticket register](tickets/README.md) · [Screenshot index](screenshots/README.md).

![Eight closed retrospective help desk cases](screenshots/209-eight-retrospective-cases-closed.webp)
*Eight imported cases in the closed-ticket filter before the controlled closure test; this is not measured operational throughput.*

![Role-separated ticket closure audit](screenshots/210g-closure-role-separated-audit-redacted.webp)
*Ticket #33 history identifies the technician's Solved transition and Employee 02's Closed transition. Administrator identifiers redacted.*

**Scope:** Retrospective cases were documented under Super-Admin, not independent requester-approved operational incidents. Ticket #33 was a controlled information request, not a technical fault. No SLA compliance or operational resolution rate is claimed.

## Prior milestone — Asset inventory and ticket-to-asset association (2026-12-27)

- Registered six VMware computers (three servers, three workstations), exceeding the five-asset target. All show In Service, Corporate Lab, verified manufacturer/model and operating system name; asset numbers distinguish servers from workstations.
- Collected live Windows and Linux guest evidence for model, OS, logical processors, RAM and IPv4; Linux disk sizes also verified. Corrected Windows model values to VMware20,1 and GLPI01 ownership to L2 Infrastructure.
- Controlled ticket #22 (ASSET-TEST-01) links WIN11-AD-LAB (asset ID 3, LAB-WS-001), and the asset's Tickets tab shows that same ticket.

[Full asset inventory runbook](asset-management/asset-inventory-runbook.md) · [CSV asset register](asset-management/asset-inventory.csv) · [Controlled association test](tickets/README.md#separate-controlled-asset-association-test-2026-12-27).

![Final six-computer asset inventory](screenshots/196-glpi-completed-asset-inventory.webp)
*All six registered computers show lifecycle status, manufacturer, type, verified model, OS and location.*

![Controlled ticket linked to workstation](screenshots/197-glpi-ticket-asset-association-redacted.webp)
*Ticket #22 displays the linked workstation and its P3 SLA pair; administrator identity masked.*

**Scope:** Manual inventory and association verified; no automated agent inventory, component/IP entry, independent technician visibility or operational incident resolution claimed.

## Prior milestone — Category routing, escalation and Linux cron verification (2026-12-26)

- Configured three active creation-only rules covering 24 exact category values; test tickets #16–18 reached the expected L1, L2 and Security groups with correct SLA pairs.
- Ticket #19: L1 documented the account-lockout handoff, administrator reassigned the ticket to L2, and the L2 technician acknowledged further investigation.
- Configured standard P2 escalation at the TTR deadline. Restored a missing Linux cron entry, verified recurring invocations, and tested a separate 10-minute 24/7 SLA.
- Ticket #21: L1 initially assigned; deadline 13:49, history entry 1489 records `cron_slaticket` adding L2 at 13:50. L1 remained assigned. The temporary SLA assignment rule was disabled after testing.

[Full implementation and validation runbook](deployment/routing-escalation-runbook.md) · [Screenshot index](screenshots/README.md) · [Controlled ticket register](tickets/README.md#separate-controlled-routing-and-escalation-tests-2026-12-26).

![Automatic escalation audit evidence](screenshots/185c-glpi-automatic-escalation-audit-redacted.webp)
*System-created history shows automatic L2 group addition following the test deadline.*

**Scope:** Controlled tests only. Standard eight-hour P2 breach timing has not been independently exercised; queue views are not strict group-isolation evidence. No technical resolution, SLA compliance or operational throughput is claimed.

## Prior milestone — Ticket classification, priorities & SLA configuration (2026-12-25)

Configured **24 ITIL categories (6 parents, 18 children), four SLA tiers, eight TTO/TTR targets and four active creation rules**. Retained GLPI's impact/urgency matrix and verified four categorized retest tickets (#12–15), with all eight displayed ownership and resolution deadlines matching the configured calendars.

- [Implementation, corrective testing and acceptance runbook](deployment/sla-configuration-runbook.md) · [SLA policy](policies/service-level-agreements.md) · [Controlled ticket register](tickets/README.md#separate-controlled-sla-tests-2026-12-25).
- [Category hierarchy](screenshots/152-glpi-itil-category-hierarchy.webp) · [Priority matrix](screenshots/153-glpi-priority-matrix.webp) · [Business hours](screenshots/154-glpi-business-hours-calendar.webp).
- [Initial inactive rules](screenshots/160a-glpi-inactive-sla-rules.webp) · [Active rules](screenshots/163-glpi-active-sla-rules.webp) · [Final test queue](screenshots/164-glpi-sla-test-queue-redacted.webp).

![Four active SLA assignment rules](screenshots/163-glpi-active-sla-rules.webp)
*Creation-only rules assign the matching TTO and TTR pair to each priority tier.*

![P3 business-hours deadline validation](screenshots/167b-glpi-p3-test-sla-redacted.webp)
*Two calculated deadlines skip nonworking hours; 8/8 deadlines matched across the four retests.*

**Limits:** Configuration and deadlines verified, not SLA compliance or technical resolutions; initial attempts and controlled retests are excluded from operational metrics. Category routing and escalation were subsequently validated in controlled tests; operational lifecycle testing remains pending.

## Prior milestone — User provisioning, groups & RBAC (2026-12-25)

Created **10 fictional employees, 3 support accounts and 7 groups** (Finance, HR, Sales, Operations; L1 Service Desk, L2 Infrastructure, Security). Configured Self-Service and Technician roles, corrected Technician administration rights to read-only user access, and tested allowed and denied actions with separate accounts.

- [Full implementation and validation runbook](deployment/rbac-validation-runbook.md) — membership matrix, permissions, test results and security account login recovery.
- [Group inventory](screenshots/130-glpi-seven-group-inventory.png) · [Account inventory](screenshots/139-glpi-fictional-account-inventory-redacted.webp) · [Technician administrative permissions](screenshots/133a-glpi-technician-administration-permissions.webp).
- [Employee01 own ticket](screenshots/147-glpi-requester-own-test-ticket.png) · [Employee02 denied same ticket](screenshots/148b-glpi-peer-requester-ticket-access-denied.webp) · [Technician denied profile administration](screenshots/144b-glpi-technician-profile-access-denied.webp).
- [Admin assigns ticket to L1 and helpdesk01](screenshots/149a-glpi-test-ticket-assignment-redacted.webp) · [Technician queue verification](screenshots/149b-glpi-technician-assigned-ticket-queue.webp).

![Same-department requester access denied](screenshots/148b-glpi-peer-requester-ticket-access-denied.webp)
*Employee02 cannot directly access Employee01's controlled ticket #2, despite both belonging to Finance.*

![Assigned ticket visible in technician queue](screenshots/149b-glpi-technician-assigned-ticket-queue.webp)
*Help Desk Technician sees the test ticket assigned to their account.*

**Evidence limits:** Shared Technician profile has See all tickets enabled; L1/L2/Security are routing groups, not independent ticket access boundaries. Record read access was tested, not a denied save attempt. Ticket #2 remains Processing (assigned); it is excluded from the 18 operational tickets and 15 technical resolutions target.

**Subsequent checkpoint:** Categories, priorities and SLA configuration verified (see latest milestone).

## Prior milestone — Linux firewall hardening complete (2026-12-24)

Implemented default-deny inbound UFW with three interface-specific rules: SSH from the authorized workstation (192.168.168.131), HTTP redirect and HTTPS from the lab subnet (192.168.168.0/24), all on GLPI01 ens34. Backed up UFW configuration, enabled low logging and remediated six accidental unrestricted IPv4/IPv6 entries. Reloaded and confirmed startup enablement; retested DNS, authorized TCP ports, blocked database/unapproved ports, SSH and trusted browser access.

- [UFW execution runbook, remediation and acceptance tests](deployment/ufw-hardening-runbook.md)
- [Initial overbroad policy](screenshots/122c-glpi-ufw-initial-overbroad-policy.webp) · [Rule removal](screenshots/122a-glpi-ufw-overly-permissive-rule-remediation.webp) · [Firewall block logs](screenshots/124-glpi-ufw-block-logs-redacted.webp)
- [Windows connectivity retest](screenshots/123c-win11-ufw-corrected-policy-retest.webp) · [Authorized SSH](screenshots/123d-win11-restricted-ssh-validation.webp) · [Secure GLPI dashboard](screenshots/126-win11-glpi-post-firewall-secure-dashboard.webp)

![Final scoped UFW rules](screenshots/125a-glpi-ufw-corrected-policy-persistence.webp)
*UFW active with three scoped rules; no unrestricted user allow rules, low logging and startup enabled.*

**Subsequent checkpoint:** Department groups, accounts and RBAC validation completed on 2026-12-25; operational ticket workflows remain pending.

## Prior milestone — Certificate lifecycle management complete (2026-12-24)

Completed the controlled early-renewal drill (15 execution steps). Generated a new RSA 3072-bit server key and CSR, verified an encrypted signing-copy VMDK, isolated GLPI01 for signing, verified the issued certificate, detached the vault, exercised rollback and corrected a stale-certificate redeployment by restarting Apache. Local TLS and Windows client trust were validated; the temporary signing copy was deleted and original VMDK hash preserved. Replacement certificate expires **2027-12-24**. This is a lab exercise, not an actual expiration incident.

- [Full renewal runbook, acceptance evidence and troubleshooting case](deployment/certificate-renewal-runbook.md)
- [Live original vs. replacement](screenshots/114a-glpi-live-original-vs-replacement.webp) · [Successful rollback](screenshots/115a-glpi-certificate-rollback-verified.webp) · [Stale-certificate diagnosis](screenshots/115b-glpi-redeployment-stale-certificate-troubleshooting.webp) · [Corrected restart and live verification](screenshots/115b-02-live-renewed-certificate-verification.webp)
- [Windows connectivity](screenshots/116a-post-renewal-network-validation.webp) · [Trusted dashboard](screenshots/116b-post-renewal-secure-dashboard.webp) · [Signing-copy cleanup](screenshots/117-glpi-signing-vmdk-cleanup-redacted.webp)

![Renewed certificate verified in Windows Edge](screenshots/116c-renewed-certificate-browser-validation.webp)
*End-to-end certificate trust and matching renewed certificate fingerprint verified on WIN11-AD-LAB after corrective redeployment.*

**Subsequent checkpoint:** UFW hardening completed (see latest milestone). Application RBAC checkpoint subsequently completed on 2026-12-25; operational ticket resolutions remain unverified.

## Prior milestone — Online CA signing-key retirement (2026-12-23)

[WINDC01 AD CS role check](screenshots/52-dc01-adcs-role-check.webp) reports Certification Authority Available (not installed). [GLPI01 TLS preflight](screenshots/53-glpi01-tls-preflight.png) confirms OpenSSL 3.5.5, NTP active and clock synchronized, Apache syntax OK and TCP/80 listener only. [Root CA generation troubleshooting](screenshots/54a-glpi-ca-generation-troubleshooting.png) records an interrupted passphrase prompt and an invalid option; [successful root CA verification](screenshots/54-glpi-root-ca-verification.webp) confirms the corrected command, self-issued CA identity, critical CA constraints and signing usage, and root-only private-key permissions. [Server key/CSR troubleshooting](screenshots/55a-glpi-server-csr-troubleshooting.png) documents corrected OpenSSL options; [signed server certificate verification](screenshots/55-glpi-server-certificate-verification.webp) confirms DNS SAN, server authentication, CA:FALSE, 365-day validity, root-only private-key mode and successful local chain/hostname verification. [Apache HTTPS runtime](screenshots/56-glpi-apache-https-verification.webp) confirms active service, HTTPS virtual host, TCP/80 and /443 listeners and HTTP 200 over certificate-validated local HTTPS. [Windows TCP/443](screenshots/57-win11-glpi-https-connectivity.webp) succeeds by FQDN. [Public CA export](screenshots/58-glpi-ca-public-export.webp) and [Windows root import](screenshots/59-win11-glpi-ca-trust.webp) confirm matching SHA-256 fingerprints and public-only CA installation in LocalMachine Root. [Trusted login](screenshots/60-win11-glpi-trusted-login.webp) and [Super-Admin dashboard](screenshots/61-win11-glpi-trusted-dashboard.webp) confirm secure browser HTTPS and authenticated access. [Apache reload and redirect verification](screenshots/62-glpi-http-redirect-verification.webp) confirms syntax OK, active service, HTTP 301 to the canonical HTTPS hostname and CA-validated HTTPS 200. [Windows HTTP redirect](screenshots/63-win11-glpi-http-redirect.webp) confirms the same 301 destination; [secure login after redirect checkpoint](screenshots/64-win11-glpi-redirect-browser.webp) confirms trusted HTTPS. [PHP Apache runtime and session cookie validation](screenshots/65-glpi-php-session-security.webp) confirms Secure, HttpOnly and SameSite=Lax in an actual HTTPS cookie response with value redacted; [authenticated dashboard](screenshots/66-win11-glpi-session-warning-resolved.webp) confirms the prior warning disappeared and Super-Admin access remains functional. [TLS policy and live negotiation](screenshots/67-glpi-tls-policy-and-negotiation.webp) confirms configured TLS 1.2/1.3 only, public document root and lab subnet allowlist; both modern protocols negotiate with certificate and hostname verification OK. [Legacy protocol attempts and listeners](screenshots/68-glpi-legacy-tls-and-listeners.webp) show TLS 1.0/1.1 attempts fail locally with “no protocols available” (not independent proof of server rejection), both services active, Apache listening on 80/443 and MariaDB bound to loopback:3306. [Windows port validation](screenshots/69-win11-glpi-final-port-validation.webp) confirms TCP/443 succeeds and TCP/3306 fails from the lab workstation. [VMware storage configuration](screenshots/70-glpi-rootca-disk-configuration-redacted.webp) (host-profile paths redacted) shows a separate 2 GB SCSI persistent, thin-provisioned single-file VMDK alongside the 40 GB OS disk. [Linux disk identification](screenshots/71-glpi-rootca-disk-identification.webp) shows /dev/sda as the OS disk and /dev/sdb as an unmounted 2 GB disk with no reported filesystem. [Encrypted vault verification](screenshots/72-glpi-rootca-luks-vault-verification.webp) confirms active LUKS2 mapping on /dev/sdb (AES-XTS, 512-bit combined key size), mounted ext4 filesystem at /mnt/glpi-ca-vault, root ownership and mode 700, and 1.9 GB free. [CA backup integrity](screenshots/73-glpi-rootca-backup-integrity.webp) confirms root-owned directory mode 700, key mode 600, identical file content and matching public CA certificate fingerprints. [Locked vault](screenshots/74-glpi-rootca-vault-locked.webp) confirms inactive mapping and unmounted LUKS disk (repeat close/unmount attempts reported already inactive). [Read-only recovery and key check](screenshots/75a-glpi-rootca-recovery-key-check-troubleshooting.webp) confirms the vault reopened, CA files remained accessible and encrypted private key validity check succeeded; public-key extraction failed at passphrase input and yielded an empty-input hash, so that attempt did not establish key-to-certificate matching. [Recovered certificate verification](screenshots/75-glpi-rootca-recovery-verification.webp) confirms root self-signature and issued server certificate chain, purpose and hostname checks OK. [Vault relocked](screenshots/76-glpi-rootca-vault-relocked.webp) confirms inactive mapping after recovery. [Corrected public-key comparison](screenshots/77-glpi-rootca-key-certificate-match.webp) confirms successful extraction of public components from the recovered private key and root CA certificate, matching SHA-256 digests and byte-for-byte equality. The key-to-certificate recovery check is complete; [Final relock verification](screenshots/77a-glpi-rootca-final-relock-verification.webp) confirms inactive LUKS mapping, an unmounted 2 GB crypto_LUKS disk and intact OS disk. [VMware hardware view](screenshots/80a-glpi-rootca-vmware-detachment-redacted.webp) shows only the 40 GB OS disk (host-profile path redacted), but [subsequent guest verification](screenshots/81a-glpi-service-verification-ca-disk-present.webp) still lists an unmounted 2 GB crypto_LUKS disk. Apache and MariaDB remain active, syntax is OK and CA-validated local HTTPS returns 200. Detachment was initially unconfirmed. [Windows browser DNS/connectivity failure](screenshots/82a-win11-glpi-dns-failure.webp) was followed by [secure authenticated dashboard recovery](screenshots/82b-win11-glpi-secure-dashboard-recovered.webp); DC01 appears powered on in the recovery view, but the specific DNS root cause remains unverified. [Final detachment and connectivity retest](screenshots/83-glpi-ca-disk-detached-and-dns-https-retest.webp) resolves the earlier discrepancy: GLPI01 now lists only its 40 GB OS disk (plus partitions, loop devices and virtual CD-ROM), the 2 GB CA disk is absent, Windows resolves the GLPI A record to 192.168.168.30 and TCP/443 succeeds. Detachment and DNS/TCP connectivity verified; [Independent backup copy integrity](screenshots/84-glpi-rootca-independent-backup-integrity-redacted.png) confirms the VMDK copy exists, identical SHA-256 hashes and matching 86,179,840-byte lengths. Host profile identifier redacted. [Recovery copy integrity](screenshots/85-glpi-ca-recovery-copy-integrity-redacted.webp) — Recovery copy created from backup variable; matching SHA-256 and PASS; E: NTFS, DriveType 3, which does not establish physical USB attachment. [Secondary disk attachment](screenshots/86-glpi-ca-recovery-disk-attachment-redacted.webp) — VMware shows secondary 2 GB SCSI disk and 40 GB OS disk; memory is selected so backing VMDK filename is not visible. Host path redacted. [Read-only vault recovery](screenshots/87-glpi-ca-recovery-readonly-mount.png) — LUKS2 mapping active read-only; ext4 mounted ro,noload (reported norecovery). [Recovered CA file permissions](screenshots/88-glpi-ca-recovery-file-permissions.webp) — Recovered CA certificate, encrypted private key, extension and CSR files present; CA directory 700 and private key 600. [Cryptographic recovery validation](screenshots/89-glpi-ca-recovery-cryptographic-validation.png) — Recovered private key valid, root self-signature OK, CA fingerprints and public key hashes match, byte comparison PASS, server chain/purpose/hostname OK after correcting mistyped open command. [Cleanup and relock](screenshots/90-glpi-ca-recovery-cleanup-and-relock.png) — Temporary public components for this test removed; LUKS mapping inactive and disk unmounted. [Post-recovery service checks](screenshots/91-glpi-ca-recovery-detachment-service-validation.webp) — Recovery disk absent from guest; Apache and MariaDB active, Apache syntax OK, local CA-validated HTTPS 200. [Secure authenticated dashboard](screenshots/92-win11-glpi-post-recovery-secure-dashboard.webp) — Authenticated Super-Admin dashboard shows secure HTTPS after recovery; standalone Windows DNS and port retest not pictured. Recovery checks passed using the staged workflow. On 2026-12-22 the lab operator confirmed that GLPI-RootCA-Recovery-Test.vmdk (not the original CA disk) was attached for recovery, the external backup drive was physically disconnected, and both GLPI01 network adapters were disconnected during recovery. These are operator-confirmed controls, not independently screenshot-verified; the VMware image does not display the backing filename. [Post-recovery Windows DNS and TCP/443 testing](screenshots/93-win11-glpi-post-recovery-dns-https-connectivity.webp) verifies A record 192.168.168.30 and successful port 443 connectivity; secure browser access is also verified. Independent recovery was completed with the stated operator-confirmed controls. **Online CA signing-key retirement completed on 2026-12-23:** [Retirement preflight](screenshots/94-glpi-ca-retirement-preflight.webp) — Both CA mappings inactive, 2 GB CA disk absent; CA and server private keys root:root mode 600; Apache points at the separate server certificate and key, specifies TLS 1.2/1.3 and has no literal reference to the old CA key path. [Pre-retirement HTTPS baseline](screenshots/95-glpi-ca-retirement-https-baseline.webp) — Certificate chain, hostname and server purpose OK; Apache and MariaDB active, syntax OK, CA-validated local HTTPS 200. [Online signing-key retirement](screenshots/96-glpi-online-ca-signing-key-removal.webp) — Targeted filename search, interactive removal of /root/glpi-lab-ca/ca.key, absence and non-symlink checks PASS; public root certificate, server certificate and server key retained; repeat filename search in specified filesystem directories returned no matches. [Post-restart HTTPS and redirect](screenshots/97-glpi-post-retirement-https-validation.webp) — Apache restarted with syntax OK, Apache/MariaDB active, certificate verification OK, HTTPS 200, HTTP 301 to canonical HTTPS hostname. [TLS 1.2/1.3 negotiation](screenshots/98-glpi-post-retirement-tls-negotiation.webp) — TLS 1.2 and TLS 1.3 handshakes succeeded with certificate and hostname verification OK. [Secure session cookie](screenshots/99-glpi-post-retirement-secure-cookie.webp) — Live response cookie attributes Secure, HttpOnly and SameSite=Lax; cookie value redacted at capture. [Windows DNS and port isolation](screenshots/100-win11-glpi-post-retirement-port-validation.webp) — GLPI FQDN resolves to 192.168.168.30; TCP/443 succeeds, TCP/3306 fails from WIN11-AD-LAB. [Trusted authenticated dashboard](screenshots/101-win11-glpi-post-retirement-secure-dashboard.webp) — Edge InPrivate authenticated Super-Admin dashboard reports secure connection without the earlier session warning. [Temporary recovery VMDK removal](screenshots/102-glpi-ca-temporary-recovery-vmdk-cleanup-redacted.webp) — Temporary staged recovery VMDK explicitly removed and absence check PASS; host profile identifiers redacted. This does not demonstrate secure erasure. This is verified logical removal of the known online key and temporary recovery file, not forensic eradication of historical snapshots, renamed copies or deleted disk blocks. Offline encrypted CA retention and public certificate trust are preserved by design; certificate lifecycle drill completed 2026-12-24, including successful rollback and corrected redeployment. UFW subsequently completed; selected application RBAC controls subsequently verified on 2026-12-25. See the [renewal runbook](deployment/certificate-renewal-runbook.md).

## AD DNS preflight (2026-12-22)

[WINDC01 DNS verification](screenshots/47-dc01-ad-dns-zone-verification.webp) confirms the live AD DNS root `corp.example.test`, NetBIOS `CORP`, primary forward zone `corp.example.test`, and WINDC01 Ethernet0 `192.168.168.20/24`. [GLPI DNS A record](screenshots/49-dc01-glpi-dns-a-record.webp) verified: `glpi.corp.example.test` → `192.168.168.30`, TTL one hour. [WIN11-AD-LAB DNS verification](screenshots/48-win11-ad-dns-resolution.webp) confirms Ethernet0 uses 192.168.168.20 and successfully resolves the AD zone SOA and DC01 address; TCP/80 retest succeeded from source 192.168.168.131. [GLPI FQDN connectivity](screenshots/50-win11-glpi-fqdn-connectivity.webp) confirms DNS A resolution, four successful ICMP replies with zero loss and TCP/80 success by name. [GLPI login page](screenshots/51-win11-glpi-fqdn-login-page.webp) loads at the FQDN over preliminary HTTP; credentials not entered.

## GLPI post-installation validation (2026-12-22)

![GLPI real baseline dashboard](screenshots/44-glpi-dashboard-non-demo.webp)

*Demonstration mode is off; visible asset, ticket, problem and change counters read zero. This is the actual baseline before service-desk exercises.*

![GLPI deactivated account login denied](screenshots/45-glpi-disabled-account-login-denied.webp)

*Negative authentication test returns an explicit account deactivated/removed message. Username not visible in this capture; test context is the previously disabled default administrator.*

[Database schema count](screenshots/46-glpi-database-table-count.webp): 447 base tables in the `glpi` schema, independently confirmed by read-only SQL.

## GLPI administrator access and account hardening (2026-12-22)

![GLPI Super-Admin dashboard showing demonstration data](screenshots/42-glpi-super-admin-dashboard.webp)

*Windows browser at the loopback-forwarded URL displays the Super-Admin dashboard. Demonstration figures are not lab inventory, ticket counts or service performance.*

![GLPI default accounts disabled](screenshots/43-glpi-default-accounts-disabled.webp)

*User management shows four default interactive accounts inactive, the dedicated administrator active and the built-in system account unchanged. Surname redacted. The subsequent deactivated-account rejection is documented above.*

## GLPI01 baseline and connectivity diagnostics (2026-12-19)

Configured a dedicated VMware virtual machine with 2 vCPUs, 4 GB RAM, 40 GB SCSI storage, NAT for updates, and a second adapter on the existing host-only VMnet1. Ubuntu Server **26.04.1 LTS** is installed and the `glpi01` hostname, local administrative access, disk/memory, network interfaces and SSH listener have been verified. Package refresh on December 18 confirmed all packages up to date, no listed upgrades and no reboot-required flag. GLPI01 now uses static host-only IPv4 `192.168.168.30/24` on ens34 while NAT DHCP and the default IPv4 route remain on ens33. On December 19, WIN11-AD-LAB reached GLPI01 via ICMP and TCP/22 and authenticated over SSH; outbound IP and DNS checks passed, and HTTPS received an HTTP 403 response. After powering on DC01 and Wazuh, both returned four ICMP replies with zero loss. The initial package refresh reported a timeout; a subsequent refresh reached all four repositories and completed without visible errors.

![GLPI01 VMware hardware settings](screenshots/01-glpi01-vm-configuration.png)

*VM provisioning evidence: resource allocation and separate NAT/internal network adapters. Local host file path redacted.*

![Installed Ubuntu release and hostname confirmation](screenshots/02-glpi01-os-verification.png)

*OS verification confirms the intended release and hostname. Unique machine identifiers redacted.*

[Deployment notes and validation](deployment/glpi-installation.md#step-16--install-and-verify-ubuntu-server) · [Full screenshot index](screenshots/README.md).

## Verified Project 1 work documented retrospectively in GLPI

These are *existing homelab exercises*, not GLPI ticket records. Some legacy case identifiers conflict with the 18-scenario project roadmap; preserve the original source evidence and assign the new `HD-...` ID only once a corresponding GLPI ticket is created.

| Evidence | Demonstrated outcome | Screenshot / source |
| --- | --- | --- |
| [Password reset](../03-Active-Directory/troubleshooting/password-reset.md) | Restored domain sign-in after password change | Source write-up |
| [Account lockout](../03-Active-Directory/troubleshooting/account-lockout.md) | Verified locked state and successful reauthentication | Source write-up |
| [Finance share permissions](../03-Active-Directory/troubleshooting/access-denied.md) | Access denied → approved group grant → access revoked | [Before](../03-Active-Directory/screenshots/finance-denied.jpg) · [Granted](../03-Active-Directory/screenshots/finance-allowed.jpg) · [Revoked](../03-Active-Directory/screenshots/finance-revoked.jpg) |
| [DNS/domain discovery](../03-Active-Directory/troubleshooting/domain-login-failure.md) | Recovered DC discovery after DNS correction | [DNS recovery](../03-Active-Directory/screenshots/dns-recovered.jpg) |
| [Group Policy scope](../03-Active-Directory/troubleshooting/group-policy-scope.md) | Restored three workstation GPOs after correcting OU placement | [Before](../03-Active-Directory/screenshots/gpo-out-of-scope.jpg) · [After](../03-Active-Directory/screenshots/gpo-restored.jpg) |
| [Onboarding](../03-Active-Directory/troubleshooting/employee-onboarding.md) | New user authenticated and tested Finance share access | Source write-up |
| [Offboarding](../03-Active-Directory/troubleshooting/employee-offboarding.md) | Disabled user, removed access, denied fresh sign-in | Source write-up |
| [Remote support](../03-Active-Directory/troubleshooting/remote-support.md) | Authorization failure and successful controlled retest | [Denied](../03-Active-Directory/screenshots/rdp-denied.jpg) · [Restored](../03-Active-Directory/screenshots/rdp-restored.jpg) |
| [Wazuh monitoring availability](case-studies/HD-009-wazuh-agent-disconnected.md) | Manager and Indexer startup recovery; post-reboot checks and fresh Windows Application telemetry verified | Source case study |

See [evidence index](screenshots/README.md) for the actual stored images and their exact provenance; screenshots above are reused via links, not duplicated or presented as GLPI proof.

## Workflow and service-management design

1. **Intake:** capture who reported the issue, user-facing symptoms, affected asset and business impact.
2. **Classification:** label an incident vs. service request and choose a service category.
3. **Prioritization:** assess **impact and urgency**, apply [fictional company SLA](policies/service-level-agreements.md).
4. **Assignment:** category-based routing to L1, L2 or Security; [escalate](policies/escalation-procedures.md) on scope, risk or skills.
5. **Investigation:** record tests, observations, timestamps, competing hypotheses and measured root cause.
6. **Resolution and validation:** record changed settings, re-test as the affected user and verify least privilege.
7. **Communication and closure:** explain the outcome to the fictional employee, log acceptance and close only when validated.
8. **Knowledge management:** publish reusable instructions with authorization and prevention notes.

## Build and evidence navigation

- [Routing, escalation and Linux cron validation runbook](deployment/routing-escalation-runbook.md) — category rules, controlled handoff, automatic breach audit and cleanup.

- [Deployment plan and verification gates](deployment/glpi-installation.md) — VM provisioning, OS installation, patch baseline and static IP verified; workstation SSH, internal peer and outbound connectivity verified; package refresh retest passed visually; package candidates meet GLPI 12 baseline requirements; Apache local HTTP verified; PHP local execution and syntax retest passed; PHP 8.5.4, XML/bcmath and Apache PHP/rewrite confirmed; MariaDB installed, local SQL access and loopback listener confirmed; database baseline hardening verified; combined post-reboot stack health passed; Windows HTTP access and database isolation verified; application account login and system-table denial verified; account inventory, character set/collation and schema/global grant scope verified; GLPI database initialization, administrator UI and disabled default account configuration verified.
- [GLPI configuration](deployment/glpi-configuration.md) — completed groups/accounts, categories, SLA configuration, routing and inventory.
- [RBAC implementation and validation runbook](deployment/rbac-validation-runbook.md) — provisioning, rights, access tests and security login recovery.
- [Security hardening checklist](deployment/security-hardening.md) — least privilege, HTTPS, UFW and service account protection.
- [UFW hardening runbook](deployment/ufw-hardening-runbook.md) — scoped policy, troubleshooting and validation.
- [Historical case import and controlled closure runbook](tickets/historical-incidents-runbook.md) — eight source-linked cases and an independently role-separated GLPI lifecycle test.
- [ITSM ticket register](tickets/README.md) — all **18** planned cases, legacy evidence links and GLPI-verification state.
- [Sample retrospective case: Finance access](tickets/HD-004-finance-share-access.md) — end-to-end ticket narrative grounded in actual Project 1 proof.
- [Sample retrospective case: DNS recovery](tickets/HD-015-domain-discovery.md) — diagnostic commands and results documented in prior project.
- [Knowledge-base templates and planned articles](knowledge-base/README.md).
- [Asset register](asset-management/asset-inventory.csv) — six registered assets and separately recorded observed guest facts.
- [Asset inventory validation runbook](asset-management/asset-inventory-runbook.md) — before/after inventory, verified ownership, and ticket-to-asset association.
- [Service-desk performance report](reports/service-desk-performance.md) — no invented throughput, completion or SLA rates.
- [Validation checklist](validation/project-validation.md) — clear distinction between verified legacy evidence and not-yet-executed ITSM steps.

## Completion goals — *not yet achieved*

1 GLPI instance · 4+ departments · 2+ technician accounts · 10 employee accounts · 18 GLPI tickets · 15+ **verified** technical resolutions · 10 knowledge articles · 4 SLA levels · 5+ inventoried assets · 2+ security escalation exercises · 1 measured report.

**Next execution gate:** Step 12.11 — HD-014 Linux Service Unavailable; complete the remaining planned scenario. Capture diagnosis, technical/user validation and requester-approved closure; keep controlled cases separate from operating metrics.

Related projects: [Active Directory](../03-Active-Directory/README.md) · [Wazuh SIEM](../07-Wazuh-SIEM/README.md) · [Threat Detection](../08-Threat-Detection-and-Incident-Response/README.md).
