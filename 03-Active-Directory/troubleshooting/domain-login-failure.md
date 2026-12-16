# Help desk ticket — Domain controller discovery failure

**Verified December 16, 2026.** A simulated workstation DNS misconfiguration on WIN11-AD-LAB caused `nltest /dsgetdc:corp.example.test /force` to return error 1355 (`ERROR_NO_SUCH_DOMAIN`).

**Recovery** Restored DC01 as the workstation DNS server and cleared the DNS client cache. Repeating the forced lookup returned `DC01.corp.example.test` at `192.168.168.20`. A subsequent workstation session returned `corp\employee01` from `whoami`.


## Simulated ticket details

**Impact and priority.** One lab workstation could not locate its domain controller. High priority for that workstation because the issue could affect domain-dependent work.

**Closure message.** I corrected the workstation’s DNS settings and verified that it can find the domain controller again. A follow-up sign-in reached the employee’s Windows session.

## Screenshot evidence

![Forced discovery returned error 1355 before the DNS fix and found DC01 after it.](../screenshots/dns-recovered.jpg)

Forced discovery returned error 1355 before the DNS fix and found DC01 after it.
