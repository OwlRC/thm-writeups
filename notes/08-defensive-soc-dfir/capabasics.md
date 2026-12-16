# CAPA: The Basics

**Room:** [CAPA: The Basics](https://tryhackme.com/room/capabasics) · Easy · Walkthrough

## Why it matters
CAPA (by Mandiant) identifies what a program can do (its capabilities) without running it, speeding up malware triage.

## Key concepts
- **Rules** match static features (strings, API calls, structure) to capabilities.
- **Output:** general info, MITRE ATT&CK tactics and techniques, Malware Behavior Catalogue (MBC), namespaces, capabilities.
- Verbose modes for detail on where each rule matched.

## Tools and commands
```bash
capa sample.exe
capa -vv sample.exe
```

## Takeaways
- CAPA quickly answers "what could this do?", which guides deeper analysis.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
