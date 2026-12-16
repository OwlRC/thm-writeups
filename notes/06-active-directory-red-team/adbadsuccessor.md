# AD: BadSuccessor

**Room:** [AD: BadSuccessor](https://tryhackme.com/room/adbadsuccessor) · Medium · Walkthrough

## Why it matters
BadSuccessor (disclosed by Akamai in 2025) abuses delegated Managed Service Accounts (dMSA) in Windows Server 2025 to escalate privileges in AD.

## Key concepts
- **Managed Service Accounts:** sMSA (single host), gMSA (multiple hosts), dMSA (new, designed to migrate and replace legacy service accounts).
- **The flaw:** a user who can create or control a dMSA object in an OU can mark it as the "successor" of any account, including Domain Admin, and then obtain a ticket carrying that account's privileges.
- **Reconnaissance:** find OUs where low-privileged users can create dMSA objects.
- Exploitation tooling exists for both Windows and Linux attack hosts.

## Defender's perspective
- No patch was available at the room's publication. Mitigation: identify and restrict who can create dMSA objects in each OU, and monitor dMSA creation and attribute changes.

## Takeaways
- New features add new attack surface. Audit OU permissions, not only group membership.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
