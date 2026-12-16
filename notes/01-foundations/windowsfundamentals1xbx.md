# Windows Fundamentals 1

**Room:** [Windows Fundamentals 1](https://tryhackme.com/room/windowsfundamentals1xbx) · Info · Walkthrough

## Why it matters
Windows dominates corporate desktops. Knowing its structure is essential for help desk work, SOC investigations and Windows privilege escalation.

## Key concepts
- Windows editions (Home vs Pro) and the desktop/GUI basics.
- **NTFS** filesystem: permissions, journaling, Alternate Data Streams (ADS) which can hide data.
- **System32** and the `%windir%` environment variable.
- **User accounts:** Administrator vs Standard user; local users and groups (`lusrmgr.msc`).
- **User Account Control (UAC):** prompts before elevating privileges, even for admins.
- **Settings vs Control Panel.**
- **Task Manager** for processes, performance and startup items.

## Defender's perspective
- Users should not run day-to-day as local admins. UAC is not a security boundary on its own.
- ADS can hide malicious content; forensic tools check for them.

## Takeaways
- NTFS permissions and local group membership are the first things to check when access "doesn't work" or works too well.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
