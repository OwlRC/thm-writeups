# Moniker Link (CVE-2024-21413)

**Room:** [Moniker Link (CVE-2024-21413)](https://tryhackme.com/room/monikerlink) · Easy · Walkthrough

## Why it matters
CVE-2024-21413 ("Moniker Link") let attackers bypass Outlook's Protected View and leak users' NTLM credential hashes, and in some cases achieve code execution, just from a crafted link in an email.

## Key concepts
- **Moniker links** in Outlook and how a crafted `file://` link with a `!` character bypassed Protected View.
- **NTLM hash leakage:** Windows tries to authenticate to the attacker's SMB server, sending the user's NetNTLMv2 hash.
- **Responder** captures the hash on the attacker side.
- CVSS critical; patched by Microsoft in February 2024.

## Defender's perspective
- Patch Office promptly; block outbound SMB (TCP 445) at the perimeter; detect emails containing `file://` links with `!`; YARA rules and Wireshark show the SMB authentication attempt.

## Takeaways
- Outbound SMB to the internet should almost never be allowed.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
