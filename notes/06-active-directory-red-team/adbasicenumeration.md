# AD: Basic Enumeration

**Room:** [AD: Basic Enumeration](https://tryhackme.com/room/adbasicenumeration) · Easy · Walkthrough

## Why it matters
How an attacker (or auditor) without credentials maps an AD network and gains a first account.

## Key concepts
- **Network mapping** to find hosts and domain controllers.
- **SMB enumeration:** shares, null and guest sessions.
- **Domain enumeration:** users, groups and password policy via LDAP, RPC and tools like enum4linux-ng and NetExec.
- **Password spraying:** one common password against many accounts, staying below lockout thresholds.

## Defender's perspective
- Disable null sessions, enforce strong password policy and MFA, monitor for spraying patterns (many accounts, one password).

## Takeaways
- The domain password policy tells both attackers and defenders how many guesses are safe.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
