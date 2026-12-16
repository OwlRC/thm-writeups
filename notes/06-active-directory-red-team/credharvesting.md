# Credentials Harvesting

**Room:** [Credentials Harvesting](https://tryhackme.com/room/credharvesting) · Medium · Walkthrough

## Why it matters
Credentials are the main currency of internal attacks. This room shows where Windows stores them and how attackers extract them.

## Key concepts
- **Credential access** (MITRE TA0006).
- **Local Windows credentials:** SAM database, registry hives, volume shadow copies.
- **LSASS memory** dumping (Mimikatz, procdump) and protections (LSA protection, Credential Guard).
- **Windows Credential Manager.**
- **Domain controller:** NTDS.dit extraction, DCSync.
- **LAPS** and reading its passwords with the right permissions.
- **Other attacks:** Kerberoasting, AS-REP roasting, SMB relay, LLMNR/NBT-NS poisoning.

## Defender's perspective
- Enable LSA protection and Credential Guard, deploy LAPS, restrict replication rights, monitor LSASS access and DCSync events.

## Takeaways
- Protecting LSASS and limiting admin credential exposure stops many attack chains.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
