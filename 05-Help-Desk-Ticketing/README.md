# Project 2 — Help Desk Ticketing & IT Service Management (ITSM)

**Status:** In progress — GLPI01 VM provisioned and Ubuntu Server installed; OS, resources, initial network configuration, SSH and package currency and static host-only IPv4 verified (Steps 1.1–1.8); Step 1.9 network connectivity verified (workstation SSH, DC01/Wazuh reachability and outbound IP/DNS); package refresh retest completed without visible errors; application package candidates checked against GLPI 12 baseline requirements (Step 2.1); Apache installed and local HTTP verified (Step 2.2); PHP 8.5.4, required CLI extensions, Apache integration and local execution verified (Step 2.3); MariaDB 11.8.6 service and local SQL access verified (Step 2.4); MariaDB account and loopback baseline verified (Step 2.5); Apache, PHP and MariaDB post-reboot health verified (Step 2.6); Windows-to-Apache access and MariaDB network isolation verified (Step 2.7); GLPI database provisioning, local account authentication, negative authorization testing and schema/global grant scope verified (Step 3 complete); GLPI 12.0.3 archive integrity and extracted files/ownership verified (Step 4 complete); Apache virtual host, public-only root, configured client allowlist and Windows setup access verified (Step 5 complete); GLPI installation and initial administration verified (Steps 6.1–6.7): Super-Admin dashboard access, four default interactive accounts disabled, deactivated-account rejection, demonstration mode off, and 447 base tables in the glpi schema. Trusted HTTPS and HTTP redirection are verified; live ticket processing is **not yet verified**.  
**Environment:** VMware Workstation · Windows Server 2025 / Active Directory · Windows 11 · Linux · Wazuh.  
**Target roles:** Help Desk Technician · Service Desk Analyst · IT Support Specialist · Technical Support Engineer · Cybersecurity Support Engineer.

> **What this project demonstrates:** Translating technical troubleshooting into an auditable service desk workflow: intake → impact/urgency → assignment → investigation → resolution → end-user verification → closure → knowledge management. This is a **simulated enterprise lab**, not production employment.

## At a glance

| Dimension | Evidence / state |
| --- | --- |
| Existing infrastructure | Active Directory, workstation troubleshooting and Wazuh artifacts already documented elsewhere in this repository |
| Ticketing platform | GLPI 12.0.3 installed; Super-Admin UI reachable through trusted HTTPS; default interactive accounts disabled |
| Existing support work | Eight previously verified AD/support exercises linked below, plus the Wazuh monitoring availability case (pending final verification) |
| New ITSM deliverables | Ticket lifecycle, SLAs, escalation policy, inventory, knowledge base, reports and 18-ticket target |
| Progress | VM provisioning, server installation, patch validation, static addressing and connectivity diagnostics documented with 87 curated screenshots; do not count retrospective cases as GLPI-resolved tickets |

## Latest milestone — Verified CA key recovery (2026-12-22)

[WINDC01 AD CS role check](screenshots/52-dc01-adcs-role-check.webp) reports Certification Authority Available (not installed). [GLPI01 TLS preflight](screenshots/53-glpi01-tls-preflight.png) confirms OpenSSL 3.5.5, NTP active and clock synchronized, Apache syntax OK and TCP/80 listener only. [Root CA generation troubleshooting](screenshots/54a-glpi-ca-generation-troubleshooting.png) records an interrupted passphrase prompt and an invalid option; [successful root CA verification](screenshots/54-glpi-root-ca-verification.webp) confirms the corrected command, self-issued CA identity, critical CA constraints and signing usage, and root-only private-key permissions. [Server key/CSR troubleshooting](screenshots/55a-glpi-server-csr-troubleshooting.png) documents corrected OpenSSL options; [signed server certificate verification](screenshots/55-glpi-server-certificate-verification.webp) confirms DNS SAN, server authentication, CA:FALSE, 365-day validity, root-only private-key mode and successful local chain/hostname verification. [Apache HTTPS runtime](screenshots/56-glpi-apache-https-verification.webp) confirms active service, HTTPS virtual host, TCP/80 and /443 listeners and HTTP 200 over certificate-validated local HTTPS. [Windows TCP/443](screenshots/57-win11-glpi-https-connectivity.webp) succeeds by FQDN. [Public CA export](screenshots/58-glpi-ca-public-export.webp) and [Windows root import](screenshots/59-win11-glpi-ca-trust.webp) confirm matching SHA-256 fingerprints and public-only CA installation in LocalMachine Root. [Trusted login](screenshots/60-win11-glpi-trusted-login.webp) and [Super-Admin dashboard](screenshots/61-win11-glpi-trusted-dashboard.webp) confirm secure browser HTTPS and authenticated access. [Apache reload and redirect verification](screenshots/62-glpi-http-redirect-verification.webp) confirms syntax OK, active service, HTTP 301 to the canonical HTTPS hostname and CA-validated HTTPS 200. [Windows HTTP redirect](screenshots/63-win11-glpi-http-redirect.webp) confirms the same 301 destination; [secure login after redirect checkpoint](screenshots/64-win11-glpi-redirect-browser.webp) confirms trusted HTTPS. [PHP Apache runtime and session cookie validation](screenshots/65-glpi-php-session-security.webp) confirms Secure, HttpOnly and SameSite=Lax in an actual HTTPS cookie response with value redacted; [authenticated dashboard](screenshots/66-win11-glpi-session-warning-resolved.webp) confirms the prior warning disappeared and Super-Admin access remains functional. [TLS policy and live negotiation](screenshots/67-glpi-tls-policy-and-negotiation.webp) confirms configured TLS 1.2/1.3 only, public document root and lab subnet allowlist; both modern protocols negotiate with certificate and hostname verification OK. [Legacy protocol attempts and listeners](screenshots/68-glpi-legacy-tls-and-listeners.webp) show TLS 1.0/1.1 attempts fail locally with “no protocols available” (not independent proof of server rejection), both services active, Apache listening on 80/443 and MariaDB bound to loopback:3306. [Windows port validation](screenshots/69-win11-glpi-final-port-validation.webp) confirms TCP/443 succeeds and TCP/3306 fails from the lab workstation. [VMware storage configuration](screenshots/70-glpi-rootca-disk-configuration-redacted.webp) (host-profile paths redacted) shows a separate 2 GB SCSI persistent, thin-provisioned single-file VMDK alongside the 40 GB OS disk. [Linux disk identification](screenshots/71-glpi-rootca-disk-identification.webp) shows /dev/sda as the OS disk and /dev/sdb as an unmounted 2 GB disk with no reported filesystem. [Encrypted vault verification](screenshots/72-glpi-rootca-luks-vault-verification.webp) confirms active LUKS2 mapping on /dev/sdb (AES-XTS, 512-bit combined key size), mounted ext4 filesystem at /mnt/glpi-ca-vault, root ownership and mode 700, and 1.9 GB free. [CA backup integrity](screenshots/73-glpi-rootca-backup-integrity.webp) confirms root-owned directory mode 700, key mode 600, identical file content and matching public CA certificate fingerprints. [Locked vault](screenshots/74-glpi-rootca-vault-locked.webp) confirms inactive mapping and unmounted LUKS disk (repeat close/unmount attempts reported already inactive). [Read-only recovery and key check](screenshots/75a-glpi-rootca-recovery-key-check-troubleshooting.webp) confirms the vault reopened, CA files remained accessible and encrypted private key validity check succeeded; public-key extraction failed at passphrase input and yielded an empty-input hash, so that attempt did not establish key-to-certificate matching. [Recovered certificate verification](screenshots/75-glpi-rootca-recovery-verification.webp) confirms root self-signature and issued server certificate chain, purpose and hostname checks OK. [Vault relocked](screenshots/76-glpi-rootca-vault-relocked.webp) confirms inactive mapping after recovery. [Corrected public-key comparison](screenshots/77-glpi-rootca-key-certificate-match.webp) confirms successful extraction of public components from the recovered private key and root CA certificate, matching SHA-256 digests and byte-for-byte equality. The key-to-certificate recovery check is complete; [Final relock verification](screenshots/77a-glpi-rootca-final-relock-verification.webp) confirms inactive LUKS mapping, an unmounted 2 GB crypto_LUKS disk and intact OS disk. [VMware hardware view](screenshots/80a-glpi-rootca-vmware-detachment-redacted.webp) shows only the 40 GB OS disk (host-profile path redacted), but [subsequent guest verification](screenshots/81a-glpi-service-verification-ca-disk-present.webp) still lists an unmounted 2 GB crypto_LUKS disk. Apache and MariaDB remain active, syntax is OK and CA-validated local HTTPS returns 200. Detachment was initially unconfirmed. [Windows browser DNS/connectivity failure](screenshots/82a-win11-glpi-dns-failure.webp) was followed by [secure authenticated dashboard recovery](screenshots/82b-win11-glpi-secure-dashboard-recovered.webp); DC01 appears powered on in the recovery view, but the specific DNS root cause remains unverified. [Final detachment and connectivity retest](screenshots/83-glpi-ca-disk-detached-and-dns-https-retest.webp) resolves the earlier discrepancy: GLPI01 now lists only its 40 GB OS disk (plus partitions, loop devices and virtual CD-ROM), the 2 GB CA disk is absent, Windows resolves the GLPI A record to 192.168.168.30 and TCP/443 succeeds. Detachment and DNS/TCP connectivity verified; [Independent backup copy integrity](screenshots/84-glpi-rootca-independent-backup-integrity-redacted.png) confirms the VMDK copy exists, identical SHA-256 hashes and matching 86,179,840-byte lengths. Host profile identifier redacted. Destination drive identity, physical removal and a recovery test using the independent copy are not shown; these, temporary public-key cleanup and online signing-key retirement remain pending.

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

## Verified work to migrate into GLPI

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
| [Wazuh monitoring availability](case-studies/HD-009-wazuh-agent-disconnected.md) | Manager diagnostics and service recovery; fresh event/reboot checks still pending | Source case study |

See [evidence index](screenshots/README.md) for the actual stored images and their exact provenance; screenshots above are reused via links, not duplicated or presented as GLPI proof.

## Workflow and service-management design

1. **Intake:** capture who reported the issue, user-facing symptoms, affected asset and business impact.
2. **Classification:** label an incident vs. service request and choose a service category.
3. **Prioritization:** assess **impact and urgency**, apply [fictional company SLA](policies/service-level-agreements.md).
4. **Assignment:** dispatch to Level 1; [escalate](policies/escalation-procedures.md) on scope, risk or skills.
5. **Investigation:** record tests, observations, timestamps, competing hypotheses and measured root cause.
6. **Resolution and validation:** record changed settings, re-test as the affected user and verify least privilege.
7. **Communication and closure:** explain the outcome to the fictional employee, log acceptance and close only when validated.
8. **Knowledge management:** publish reusable instructions with authorization and prevention notes.

## Build and evidence navigation

- [Deployment plan and verification gates](deployment/glpi-installation.md) — VM provisioning, OS installation, patch baseline and static IP verified; workstation SSH, internal peer and outbound connectivity verified; package refresh retest passed visually; package candidates meet GLPI 12 baseline requirements; Apache local HTTP verified; PHP local execution and syntax retest passed; PHP 8.5.4, XML/bcmath and Apache PHP/rewrite confirmed; MariaDB installed, local SQL access and loopback listener confirmed; database baseline hardening verified; combined post-reboot stack health passed; Windows HTTP access and database isolation verified; application account login and system-table denial verified; account inventory, character set/collation and schema/global grant scope verified; GLPI database initialization, administrator UI and disabled default account configuration verified.
- [Configuration plan](deployment/glpi-configuration.md) — employee/technician accounts, department groups, ITIL categories and inventory.
- [Security hardening checklist](deployment/security-hardening.md) — least privilege, HTTPS and service account protection.
- [ITSM ticket register](tickets/README.md) — all **18** planned cases, legacy evidence links and GLPI-verification state.
- [Sample retrospective case: Finance access](tickets/HD-004-finance-share-access.md) — end-to-end ticket narrative grounded in actual Project 1 proof.
- [Sample retrospective case: DNS recovery](tickets/HD-015-domain-discovery.md) — diagnostic commands and results documented in prior project.
- [Knowledge-base templates and planned articles](knowledge-base/README.md).
- [Asset register](asset-management/asset-inventory.csv) — **candidate assets; verify facts before marking inventoried**.
- [Service-desk performance report](reports/service-desk-performance.md) — no invented throughput, completion or SLA rates.
- [Validation checklist](validation/project-validation.md) — clear distinction between verified legacy evidence and not-yet-executed ITSM steps.

## Completion goals — *not yet achieved*

1 GLPI instance · 4+ departments · 2+ technician accounts · 10 employee accounts · 18 GLPI tickets · 15+ **verified** technical resolutions · 10 knowledge articles · 4 SLA levels · 5+ inventoried assets · 2+ security escalation exercises · 1 measured report.

**Next execution gate:** Live AD DNS zone, workstation resolver, A record, FQDN resolution, ping, TCP/80 and HTTP login page verified; DC01 CA role not installed and OpenSSL/time/Apache preflight verified; dedicated lab root CA created and inspected; SAN-matching server certificate issued and verified; Apache HTTPS activated and local certificate validation plus Windows TCP/443 verified; Windows CA trust and authenticated HTTPS verified; HTTP redirection and PHP secure-cookie warning resolution verified; final TLS configuration and modern protocol negotiation verified; protect CA key offline. Confirm a fresh named admin login after negative testing if not already done. Import verified lab cases later as **retrospective simulations** with accurate timestamps and no fictitious SLA compliance.

Related projects: [Active Directory](../03-Active-Directory/README.md) · [Wazuh SIEM](../07-Wazuh-SIEM/README.md) · [Threat Detection](../08-Threat-Detection-and-Incident-Response/README.md).
