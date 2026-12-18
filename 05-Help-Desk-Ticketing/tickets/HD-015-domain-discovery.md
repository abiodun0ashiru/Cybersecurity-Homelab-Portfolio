# HD-015 — Domain controller discovery failure

**Case type:** Retrospective Project 1 diagnostic exercise; **not yet created or closed in GLPI**.  
**Source:** [Verified troubleshooting case](../../03-Active-Directory/troubleshooting/domain-login-failure.md).  
**Affected system:** Windows workstation `WIN11-AD-LAB`.  
**Impact:** Domain-dependent features unavailable on a single workstation. Priority was marked high in original support write-up; map actual GLPI priority when configured.

## Symptoms and diagnosis

A deliberately incorrect workstation DNS configuration caused a forced domain-controller discovery attempt to fail with **error 1355 (`ERROR_NO_SUCH_DOMAIN`)**.

```powershell
nltest /dsgetdc:corp.example.test /force
```

Restoring the workstation's DNS server to DC01 and clearing the DNS client cache recovered domain discovery. The retest identified `DC01.corp.example.test` at `192.168.168.20`; a follow-up session returned `corp\\employee01` from `whoami`.

![Before/after DNS-based domain discovery.](../../03-Active-Directory/screenshots/dns-recovered.jpg)

*Figure 1 — Failed discovery followed by DC01 resolution after DNS correction (original Project 1 evidence).*

## Root cause and prevention

**Observed root cause:** Workstation DNS pointed away from the AD domain DNS resolver. Document original adapter settings and test both name resolution and secure channel before/after changes.

## Example employee closure note

'Corrected the workstation DNS configuration and verified that it can locate the domain controller. The employee session was rechecked successfully.'

## Remaining ITSM work

- [ ] Create the retrospective scenario in GLPI with correct native ticket ID.
- [ ] Assign correct category, priority, assignee and affected asset.
- [ ] Record a solution and link evidence.
- [ ] Exclude retrospective work from live SLA measurements.
