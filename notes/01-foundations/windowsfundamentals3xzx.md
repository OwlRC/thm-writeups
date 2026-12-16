# Windows Fundamentals 3

**Room:** [Windows Fundamentals 3](https://tryhackme.com/room/windowsfundamentals3xzx) · Info · Walkthrough

## Why it matters
The built-in protections Windows provides and how to check their status.

## Key concepts
- **Windows Update** and why patching matters (most exploited vulnerabilities already have patches).
- **Windows Security:** virus and threat protection (Microsoft Defender), firewall and network protection, app and browser control (SmartScreen), device security (Core isolation, Memory integrity, TPM).
- **Windows Firewall** profiles: domain, private, public.
- **BitLocker:** full disk encryption, ideally with a TPM.
- **Volume Shadow Copy Service (VSS):** snapshots used for restore; ransomware often deletes them.

## Defender's perspective
- Deleting shadow copies (`vssadmin delete shadows`) is a strong ransomware indicator worth alerting on.
- Defender tamper protection stops attackers from simply turning AV off.

## Takeaways
- Check: updates current, Defender on, firewall on all profiles, BitLocker on laptops. That is a quick endpoint health check.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
