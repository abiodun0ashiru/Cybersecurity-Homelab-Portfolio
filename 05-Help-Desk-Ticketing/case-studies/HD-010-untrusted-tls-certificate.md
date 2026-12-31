# HD-010 — Untrusted TLS certificate

**Scope:** Step 12.8 · GLPI #40 · December 31, 2026 · controlled lab incident · Closed after requester approval.

## Symptom and triage

Employee07 reported that Wazuh Dashboard HTTPS access from WIN11-HELPDESK was blocked by a browser privacy warning. Business impact: security monitoring visibility and investigations could be delayed. Security > Certificate and TLS; Medium urgency, impact and priority; assigned to Security / Security Analyst, workstation linked. GLPI displayed P3 TTO January 1, 2027 10:00 and TTR January 5 14:00 (UI timezone unverified).

![Original browser privacy warning](../screenshots/218d-hd010-browser-trust-warning.webp)

## Diagnosis

- Baseline Wazuh Manager, Indexer and Dashboard active; TCP listeners 443, 1514 and 1515 present, Indexer 9200 loopback; two agents active. Windows TCP 443 succeeded even though ICMP ping failed. This isolated HTTPS reachability from certificate trust.
- Both Windows root stores returned no matching Wazuh Lab Root CA before repair. The browser showed Not secure and the leaf certificate issued by Wazuh Lab Root CA.
- Server configuration showed TLS enabled and the existing dashboard certificate in use. OpenSSL displayed subject wazuh-dashboard, issuer Wazuh Lab Root CA, validity November 29, 2026–November 29, 2027, and SAN including 192.168.168.10, 127.0.0.1 and wazuh-dashboard. The browser and server SHA-256 leaf fingerprints align.
- OpenSSL verified server purpose and IP identity using the authorized CA (OK); server-side curl with the explicit CA returned HTTP 302 to /app/login?. The evidence supports a missing client trust anchor rather than a name mismatch, expiry or unavailable dashboard.

![Missing matching trust anchor before import](../screenshots/218c-hd010-root-trust-precheck.webp)

![Server purpose and IP verification successful](../screenshots/218i-wazuh-certificate-verification.webp)

## Remediation and verification

1. Exported the authorized **public** root CA from the server as a DER .cer, computed SHA-256 and transferred the certificate using SCP. The Windows file hash matched the source hash. The capture shows first-use SSH host-key acceptance and two rejected password attempts before a successful transfer; independent host-key verification was not captured.
2. Imported the verified public certificate using PowerShell into `Cert:\CurrentUser\Root` only. Confirmed the root subject, issuer, thumbprint and validity. No server leaf replacement or private-key transfer is evidenced.
3. Rechecked TCP 443 and HTTPS. Strict Windows curl returned `CRYPT_E_NO_REVOCATION_CHECK (0x80092012)`. The one-command `--ssl-revoke-best-effort` retest returned HTTP 302 to /app/login?. This is a scoped diagnostic relaxation of revocation availability, **not full revocation validation**; no global revocation disable, insecure curl mode or browser warning bypass was used in the captured repair.
4. Opened the dashboard on the affected Windows workstation: trusted HTTPS indicator visible, authentication successful, two active agents and zero disconnected shown. Later Linux health checks again showed three active services and both agents; temporary public CA export removed without a visible error. No separate file-absence check captured.

![Current-user certificate import and verification](../screenshots/218l-hd010-current-user-root-import.webp)

![Windows revocation diagnostic and HTTP redirect](../screenshots/218m-hd010-curl-revocation-diagnostic.webp)

![Authenticated dashboard over HTTPS, two active endpoints](../screenshots/218n-hd010-trusted-dashboard-redacted.webp)

## Ticket lifecycle

| GLPI UI time (timezone not independently confirmed) | Actor | Evidence |
| --- | --- | --- |
| 21:27:27 | Employee07 | Incident created; Processing (assigned) |
| 21:28 | Administrator | Linked WIN11-HELPDESK and Security Analyst |
| 22:00 | Security Analyst | Investigation follow-up |
| 22:00:57 | Security Analyst | Solution submitted; Solved |
| 22:01:32 | Employee07 | Accepted solution; Closed |

18 historical entries establish the lifecycle. UI elapsed time: 33m30s to solution and 34m05s to closure, not outage duration or measured operating SLA attainment.

![Final Closed ticket following requester acceptance](../screenshots/218t-hd010-ticket-closed.webp)

[Role-separated audit](../screenshots/218u-hd010-history-redacted.webp) · [Requester acceptance](../screenshots/218s-hd010-requester-accepted.webp) · [Classification and asset linkage](../screenshots/218g-hd010-classification-redacted.webp).

## Separate infrastructure finding

A Linux watchdog soft lockup appeared on the Wazuh VM during validation. The later service/agent check was healthy, but this does not establish permanent recovery or a causal relationship with TLS or the earlier Indexer timeout. [Standalone finding and diagnostic follow-up](../../06-Linux-Administration/troubleshooting/wazuh-kernel-soft-lockup/README.md). Not a separate GLPI incident.

## Evidence register

| Capture | What it verifies |
| --- | --- |
| [218a](../screenshots/218a-wazuh-service-port-baseline-redacted.webp) | Wazuh baseline: all three services active, listeners and both agents |
| [218b](../screenshots/218b-hd010-tcp-baseline-redacted.webp) | WIN11-HELPDESK TCP/443 reachable; ICMP ping false |
| [218c](../screenshots/218c-hd010-root-trust-precheck.webp) | No matching Wazuh Lab Root CA in CurrentUser or LocalMachine Root stores |
| [218d](../screenshots/218d-hd010-browser-trust-warning.webp) | Browser privacy warning and Not secure status |
| [218e](../screenshots/218e-hd010-browser-certificate.webp) | Dashboard leaf subject, issuer, validity and SHA-256 fingerprint |
| [218f](../screenshots/218f-hd010-requester-intake.webp) | Employee07 reported incident and business impact |
| [218g](../screenshots/218g-hd010-classification-redacted.webp) | Classification, Security assignment, associated workstation and P3 deadline targets |
| [218h](../screenshots/218h-wazuh-certificate-config.webp) | TLS enabled, configured certificate, issuer, dates, SHA-256 and IP SAN |
| [218i](../screenshots/218i-wazuh-certificate-verification.webp) | OpenSSL server-purpose/IP verification OK; explicit-CA curl returns 302 |
| [218j](../screenshots/218j-wazuh-public-ca-export-hash.webp) | Public CA exported as DER certificate and hashed on Linux |
| [218k](../screenshots/218k-hd010-ca-transfer-hash-redacted.webp) | SCP public CA transfer and matching SHA-256 on Windows |
| [218l](../screenshots/218l-hd010-current-user-root-import.webp) | Certificate imported into CurrentUser Root and verified |
| [218m](../screenshots/218m-hd010-curl-revocation-diagnostic.webp) | TCP/443 success; strict Schannel revocation failure; best-effort retest 302 |
| [218n](../screenshots/218n-hd010-trusted-dashboard-redacted.webp) | Authenticated dashboard over HTTPS with browser padlock and two active agents |
| [218o](../screenshots/218o-wazuh-kernel-soft-lockup.webp) | Kernel watchdog reports CPU#0 stuck for 22 seconds; cause unresolved |
| [218p](../screenshots/218p-wazuh-final-health-cleanup-redacted.webp) | Later service/agent status active; temporary exported CA copy removed |
| [218q](../screenshots/218q-hd010-technician-followup.webp) | Security Analyst investigation and documented remediation |
| [218r](../screenshots/218r-hd010-ticket-solved.webp) | Technician solution and Solved state |
| [218s](../screenshots/218s-hd010-requester-accepted.webp) | Employee07 Self-Service acceptance |
| [218t](../screenshots/218t-hd010-ticket-closed.webp) | Closed status, accepted solution and close date |
| [218u](../screenshots/218u-hd010-history-redacted.webp) | 18 audit entries showing separated actor transitions |

**Outcome:** Trusted browser access restored for the affected Windows user and the simulated incident closed. Revocation infrastructure and kernel soft lockup investigation remain separate limitations. No production throughput or SLA compliance claimed.

[Project README](../README.md) · [Step 12 runbook](../tickets/step12-technical-incidents-runbook.md) · [Wazuh TLS documentation](../../07-Wazuh-SIEM/documentation/03-ssl-tls-remediation.md)
