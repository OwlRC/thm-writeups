# AD: Authenticated Enumeration

**Room:** [AD: Authenticated Enumeration](https://tryhackme.com/room/adauthenticatedenumeration) · Medium · Walkthrough

## Why it matters
With any valid domain account, a lot of AD can be read. This shows what is exposed and how attack paths are found.

## Key concepts
- **AS-REP roasting:** accounts without Kerberos pre-authentication leak crackable material.
- **Manual enumeration** with built-in tools (net, PowerShell).
- **BloodHound** graphs relationships to find paths to Domain Admin.
- **PowerShell ActiveDirectory module and PowerView** for user, group, computer and ACL queries.

## Defender's perspective
- Require Kerberos pre-auth, run BloodHound yourself to find and fix attack paths, and monitor LDAP queries.

## Takeaways
- Run BloodHound on your own lab domain. It is one of the best tools for understanding AD security.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
