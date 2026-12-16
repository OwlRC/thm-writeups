# NoScope: Finding RCE

**Room:** [NoScope: Finding RCE](https://tryhackme.com/room/noscoperce) · Medium · Walkthrough

## Why it matters
Shows a Java sandbox escape (CVE-2026-35482) in Alf.io, an open-source event ticketing platform, found by an AI-based automated pentesting platform (NoScope), and what continuous automated testing looks like.

## Key concepts
- **Alf.io extensions** let admins run JavaScript in a Mozilla Rhino sandbox.
- **Blocklist-based sandboxing:** dangerous class names are blocked by pattern, but an exposed binding allowed reaching Java classes indirectly, leading to command execution.
- **Impact:** admin-level access becomes OS command execution.
- **AI-assisted pentesting:** agents map attack surface, build an attack graph and validate exploitability before reporting.
- **Continuous testing:** retesting on every deploy or new CVE.

## Defender's perspective
- Blocklists are weak sandboxes; use proper isolation and allow lists. Patch Alf.io, restrict admin access, and monitor extension changes.

## Takeaways
- "Can't name the dangerous thing" does not mean "can't reach the dangerous thing."

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
