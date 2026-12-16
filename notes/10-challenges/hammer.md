# Hammer

**Room:** [Hammer](https://tryhackme.com/room/hammer) · Medium · Challenge

## What the challenge practises
A web challenge focused on bypassing authentication mechanisms and reaching remote code execution.

## Skills exercised
- Content discovery and reading application clues (Gobuster, ffuf).
- Analysing authentication and recovery flows, including rate limiting behaviour.
- Working with tokens and how the application validates them.
- Turning authenticated access into command execution.

## Lessons
- Rate limiting must key on something the attacker cannot control.
- Token validation must check signature, keys and claims strictly.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
