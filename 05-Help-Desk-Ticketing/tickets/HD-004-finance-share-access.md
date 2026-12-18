# HD-004 — Finance shared-folder access denied

**Case type:** Retrospective Project 1 technical-support exercise; **not yet created or closed in GLPI**.  
**Source:** [Project 1 verified write-up](../../03-Active-Directory/troubleshooting/access-denied.md).  
**Environment:** DC01 file share, AD security groups, Windows workstation, fictional `CORP\\employee04`.  
**Impact:** One employee requesting temporary Finance access. **Priority:** Normal / proposed P3, not measured by GLPI.

## Symptom and investigation

The workstation initially denied access to the Finance SMB share. The exercise evaluated group-based authorization and the effective access state.

![Access denied before approved grant.](../../03-Active-Directory/screenshots/finance-denied.jpg)

*Figure 1 — Initial permission denial on the Finance share; this image predates GLPI deployment.*

## Authorized resolution and verification

Temporary Finance group access was granted to the test employee. A retest confirmed the account could create `employee04-access-retest` on the share.

![Access permitted after authorized membership change.](../../03-Active-Directory/screenshots/finance-allowed.jpg)

*Figure 2 — Access granted and file creation verified.*

After the simulated assignment, the grant was removed and access denied again.

![Access denied after revocation.](../../03-Active-Directory/screenshots/finance-revoked.jpg)

*Figure 3 — Least-privilege cleanup verified.*

## Example end-user closure note

'Your temporary Finance access was tested successfully. Once the assignment ended, the temporary authorization was removed and access restrictions were confirmed.'

## Remaining ITSM work

- [ ] File as a **retrospective lab incident** in GLPI.
- [ ] Record actual GLPI ticket number, category, assignee and timestamps.
- [ ] Link the affected asset and documented authorization.
- [ ] Verify requester-facing solution and status.
- [ ] Exclude historical case from live SLA performance measures.
