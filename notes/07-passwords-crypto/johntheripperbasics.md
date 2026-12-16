# John the Ripper: The Basics

**Room:** [John the Ripper: The Basics](https://tryhackme.com/room/johntheripperbasics) · Easy · Walkthrough

## Why it matters
John the Ripper cracks password hashes offline, showing why hashing algorithm choice and password strength matter.

## Key concepts
- **Hashes vs encryption.**
- **Identifying hash types** (hash-identifier, name-that-hash).
- **Formats:** raw MD5/SHA, NTLM, Linux shadow (with unshadow).
- **Modes:** wordlist, single crack (mangles usernames), custom rules.
- **zip2john, rar2john, ssh2john** to crack protected archives and keys.

## Tools and commands
```bash
john --wordlist=rockyou.txt --format=raw-md5 hash.txt
unshadow passwd shadow > unshadowed.txt
zip2john file.zip > zip.hash && john zip.hash
```

## Defender's perspective
- Use slow, salted algorithms (bcrypt, Argon2) and long passphrases.

## Takeaways
- Fast hashes like MD5 and NTLM fall quickly to wordlists.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
