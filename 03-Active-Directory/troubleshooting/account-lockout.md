# Help desk ticket — Account lockout

**Verified December 16, 2026.** The lab baseline showed a threshold of zero and no lockout despite failed sign-ins. DC01 applied the `Lab-Employee03-Lockout` fine-grained policy directly to `employee03`, with a threshold of three and a ten-minute observation window and lockout duration.

**Verification** DC01 reported `LockedOut = True` and `badPwdCount = 3`. The subsequent sign-in on WIN11-AD-LAB returned `corp\employee03` from `whoami`, confirming restored access. The screenshots capture the locked state and successful sign-in.

## Workflow illustration

![Account lockout workflow showing the applied threshold, confirmed lockout, and restored sign-in.](../visuals/account-lockout.svg)

*Illustration reconstructed from the verified ticket results.*
