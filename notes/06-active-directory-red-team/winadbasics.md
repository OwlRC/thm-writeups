# Active Directory Basics

**Room:** [Active Directory Basics](https://tryhackme.com/room/winadbasics) · Easy · Walkthrough

## Why it matters
Active Directory runs identity and access in most corporate networks. It is central to help desk work and to most internal attacks.

## Key concepts
- **Windows domains** and **domain controllers**.
- **AD objects:** users, machines, security groups; built-in groups such as Domain Admins and Account Operators.
- **Organisational Units (OUs)** for structure and policy; **delegation** of admin rights over OUs (for example password resets for help desk).
- **Group Policy Objects (GPOs)** pushed via SYSVOL.
- **Authentication:** Kerberos (default, ticket-based) and NetNTLM (legacy challenge-response).
- **Trees, forests and trusts.**

## Tools
Active Directory Users and Computers, Group Policy Management, `gpupdate /force`.

## Defender's perspective
- Delegate the minimum rights needed, keep Domain Admins tiny, and audit GPO changes.

## Takeaways
- Help desk tasks like password resets and unlocking accounts are AD delegation in action, and a common attack target.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
