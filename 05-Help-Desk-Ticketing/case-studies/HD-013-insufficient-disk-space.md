# HD-013 — Insufficient disk space

**Step 12.10 · GLPI #43 · 2027-01-02 · Controlled homelab incident · Closed**

## Scenario and safety boundary

Employee09 reported a blocked file transfer on WIN11-HELPDESK. The simulation used a dedicated 512 MiB fixed-size VHDX at `C:\HD013-Lab\HD013-Test.vhdx`, not the Windows system volume. Disk Management configured an NTFS data partition labeled HD013-TEST and assigned R:. The original C: baseline was healthy (62.83 GiB total, 33.54 GiB free); Print Spooler and WazuhSvc were Running. No operating system or production data was intentionally filled or removed.

## Supplemental troubleshooting — VHDX access and remount

1. Initial Disk Management showed the healthy test partition without a drive letter; `Get-Volume -DriveLetter R` failed. Assigned R: using Disk Management and validated Healthy NTFS, 494 MiB total and 480.07 MiB free.
2. A folder lookup failed because `R:\HD013-Lab` did not yet exist. Later, `New-Item` failed because R: itself was missing. The 64 MiB source file `C:\HD013-Lab\HD013-Transfer.bin` was successfully created independently (67,108,864 bytes).
3. `Get-DiskImage -ImagePath "C:\HD013-Lab\HD013-Test.vhdx"` reported Attached False; `Get-Disk` showed only disk 0. This established the immediate reason for the later missing volume, not why the image detached.
4. `Mount-DiskImage -ImagePath "C:\HD013-Lab\HD013-Test.vhdx"` succeeded. Rechecked Attached True, disk 1 (536,870,912 bytes) Healthy/Online, R: Healthy and NTFS. Created `R:\HD013-Lab`; `Test-Path` returned True. No reformat or system partition modification was needed.

![Detached image and system disk only](../screenshots/220x04-hd013-vhdx-detached-redacted.webp)
![Remounted VHDX and accessible folder](../screenshots/220x05-hd013-vhdx-remounted.webp)

The reason for the unexpected detachment was not established, and automatic mounting or post-reboot persistence was not tested. This is a supplemental setup finding within HD-013, not a second ticket.

## Reproduction, diagnosis and corrective action

- Guarded the test by checking R: label HD013-TEST and size between 300 and 600 MiB, refusing to overwrite an existing fill file or allocate with inadequate space. Created `R:\HD013-Lab\HD013-Fill.bin` with `fsutil file createnew`, reserving 32 MiB free.
- Explorer displayed a red capacity bar and a copy error requiring an additional 32 MB for the 64 MiB transfer. PowerShell verified 494 MiB capacity, 462 MiB used (93.52%), 32 MiB free; `Get-ChildItem` identified the 448.06 MiB disposable file (469,827,584 bytes). The measured available space was insufficient for the transfer.
- Previewed deletion with `Remove-Item -LiteralPath "R:\HD013-Lab\HD013-Fill.bin" -WhatIf`, then performed the authorized exact-path deletion. `Test-Path` returned False. No wildcard cleanup or unrelated files were targeted.
- Retried the original transfer, verified the 64 MiB file in Explorer and independently compared source/destination SHA-256 hashes with `Get-FileHash`; HashesMatch True.

| Measurement | Result |
| --- | --- |
| Test volume capacity | 494 MiB (Explorer displays 493 MB due to rounding) |
| Free before incident remediation | 32 MiB |
| Space recovered | 448.06 MiB |
| Free immediately after remediation | 480.06 MiB |
| File transferred | 64 MiB |
| Free after transfer | 416.06 MiB |
| Source/destination integrity | SHA-256 match |

PowerShell reports these values using its binary `1MB` unit (MiB); screenshot labels display MB. The figures are measurements of the test volume, not system-drive capacity.

![User-facing insufficient disk space error](../screenshots/220g-hd013-transfer-failure.webp)
![Measured recovery after exact-path cleanup](../screenshots/220k-hd013-safe-cleanup.webp)
![File integrity verified](../screenshots/220m-hd013-sha256-match.webp)

## Post-remediation and cleanup verification

At 08:50:28 Windows displayed time, C: and R: were Healthy; R: had 416.06 MiB free, Print Spooler and WazuhSvc Running, and TCP 1514 to 192.168.168.10 succeeded. This is a service and transport check, not proof of new SIEM telemetry. It also confirms Print Spooler Running after the prior supplemental printer test (not a new print-job retest). After closure, R: was absent, C: Healthy with 33.03 GiB free, and a final `Get-DiskImage` explicitly returned Attached False. The VHDX file remained on disk; deletion of the VHDX or source transfer file is not claimed.

![Final detached image verification](../screenshots/220u-hd013-cleanup-detached.webp)

## Ticket lifecycle and documentation quality

| Field | Verified value |
| --- | --- |
| GLPI identifier | #43 / HD-013 |
| Requester | Employee09 |
| Category | Files and Permissions > Disk Space |
| Priority / urgency / impact | Medium / Medium / Medium |
| Assigned group | L2 - Infrastructure (creation-time routing) |
| Linked asset | WIN11-HELPDESK |
| TTO / TTR targets | 2027-01-04 10:00 / 2027-01-06 14:00 |
| Opening / resolution / closure | 2027-01-02 13:41:06 / 13:54:07 / 13:54:51 |
| Elapsed opening to resolution / closure | 13m 01s / 13m 45s |
| Solution to closure | 44s |

GLPI displayed timestamps are reported as shown; timezone not independently verified. The history records the L2 group at 13:41, linked asset and Infrastructure Technician added as **Requester** at 13:42 (actor-field discrepancy, not individual technician assignment), technician-profile follow-up at 13:53, solution at 13:54 and Employee09 acceptance/closure. The named technician did perform the work and submit the solution, but the actor field is not evidence of individual assignment. Resolution precedes the displayed TTR, not an operating SLA compliance or first-human-response metric.

The captured follow-up and solution contain unfilled placeholders ([available space], [recovered space], [before], [after]); the solution also contains literal Markdown markers. Published copies 220o–220r add a clearly labeled post-capture correction banner from the PowerShell measurements and preserve the original ticket body. The underlying GLPI record and history were not edited or reopened to imply a correction. In future, fill measured values and verify actor roles before submitting the solution.

![Requester-approved closed ticket with transparent correction](../screenshots/220r-hd013-closed-ticket-annotated.webp)

**Outcome:** controlled file transfer restored; file integrity verified; test volume detached; requester accepted and closed. Preventive recommendations: monitor free capacity, investigate unexpected growth, and obtain authorization before deleting files.

## Evidence register

26 selected captures dated January 2, 2027. Redundant screenshots omitted, identifying values masked or cropped, source captures retained privately. Annotated GLPI screenshots are not raw records; their numeric banner is a later correction supported by 220j, 220k and 220n.

| Capture | Verification |
| --- | --- |
| [220a](../screenshots/220a-hd013-baseline.webp) | Pre-test C: healthy, 33.54 GiB free; Print Spooler and WazuhSvc Running (also closes prior spooler retest verification gap). |
| [220b](../screenshots/220b-hd013-vhdx-creation.webp) | Fixed-size 512 MiB VHDX configuration in Disk Management. |
| [220c](../screenshots/220c-hd013-drive-letter-assigned.webp) | R: assigned to HD013-TEST, healthy NTFS test volume. |
| [220d](../screenshots/220d-hd013-test-volume-baseline.webp) | Healthy 494 MiB R: volume, 480.07 MiB free (97.18%). |
| [220e](../screenshots/220e-hd013-controlled-low-space.webp) | Guarded test fill file creation: 32 MiB free, 93.52% used. |
| [220f](../screenshots/220f-hd013-explorer-low-space-redacted.webp) | Explorer red capacity bar, 32 MB free; personal sidebar label masked. |
| [220g](../screenshots/220g-hd013-transfer-failure.webp) | 64 MiB copy fails; an additional 32 MB is needed. |
| [220h](../screenshots/220h-hd013-requester-intake.webp) | Employee09 self-service incident intake. |
| [220i](../screenshots/220i-hd013-classification-redacted.webp) | Classification, medium priority, L2 group routing, linked asset and P3 deadlines; named technician mistakenly listed as requester. |
| [220j](../screenshots/220j-hd013-root-cause.webp) | PowerShell confirms 448.06 MiB fill file, 32 MiB free versus 64 MiB requested, SufficientSpace False. |
| [220k](../screenshots/220k-hd013-safe-cleanup.webp) | Previewed exact file deletion with WhatIf, removed only disposable test file; 448.06 MiB recovered. |
| [220l](../screenshots/220l-hd013-copy-success-redacted.webp) | Successful 64 MiB transfer on R:; personal sidebar label masked. |
| [220m](../screenshots/220m-hd013-sha256-match.webp) | Matching source and destination SHA-256 hashes (HashesMatch True). |
| [220n](../screenshots/220n-hd013-post-remediation-health.webp) | C: and R: healthy; R: 416.06 MiB free; both services Running and TCP 1514 succeeds. |
| [220o](../screenshots/220o-hd013-technician-followup-annotated.webp) | Technician investigation follow-up; post-capture numeric correction above original ticket. |
| [220p](../screenshots/220p-hd013-solution-annotated.webp) | Technician solution, Solved; annotated verified values above original placeholders. |
| [220q](../screenshots/220q-hd013-requester-approval-annotated.webp) | Employee09 acceptance, with post-capture storage correction. |
| [220r](../screenshots/220r-hd013-closed-ticket-annotated.webp) | Closed #43, resolution and closure timestamps, P3 deadlines; annotated numeric correction. |
| [220s](../screenshots/220s-hd013-history-redacted.webp) | 18 audit entries document group assignment, asset link, requester-role discrepancy, solution and Employee09 closure. |
| [220t](../screenshots/220t-hd013-cleanup-volume-absent.webp) | Cleanup R: absent, C: Healthy with 33.03 GiB free. |
| [220u](../screenshots/220u-hd013-cleanup-detached.webp) | Explicit final Get-DiskImage Attached False; source VHDX still exists. |
| [220x01](../screenshots/220x01-hd013-volume-without-letter.webp) | Initial NTFS volume shown without drive letter. |
| [220x02](../screenshots/220x02-hd013-missing-drive-error.webp) | Get-Volume R fails before R: assignment. |
| [220x03](../screenshots/220x03-hd013-drive-disappeared.webp) | Later R: disappears; folder creation fails but source transfer file on C: is successfully created. |
| [220x04](../screenshots/220x04-hd013-vhdx-detached-redacted.webp) | Get-DiskImage Attached False, only system disk present; cropped and serial masked. |
| [220x05](../screenshots/220x05-hd013-vhdx-remounted.webp) | Mount-DiskImage restores Attached True, online virtual disk and healthy R:; test folder created and Test-Path True. |

[Project README](../README.md) · [Technical walkthroughs](../tickets/step12-technical-incidents-runbook.md) · [Ticket register](../tickets/README.md)
