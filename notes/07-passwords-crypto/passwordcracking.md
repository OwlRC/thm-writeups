# Password Cracking

**Room:** [Password Cracking](https://tryhackme.com/room/passwordcracking) · Easy · Walkthrough

## Why it matters
A refreshed look at how passwords are stored and cracked with Hashcat and John.

## Key concepts
- **Storage:** plaintext (never), unsalted hashes, salted hashes, slow KDFs.
- **Identifying hash types.**
- **Attack strategies:** dictionary, rules, masks, brute force, hybrid.
- **Hashcat** modes (-m) and attack modes (-a); John formats.

## Tools and commands
```bash
hashcat -m 0 -a 0 hashes.txt rockyou.txt
hashcat -m 1000 -a 3 ntlm.txt ?u?l?l?l?l?d?d
```

## Takeaways
- Length beats complexity: long passphrases resist masks and rules.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
