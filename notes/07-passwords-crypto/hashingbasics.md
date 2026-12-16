# Hashing Basics

**Room:** [Hashing Basics](https://tryhackme.com/room/hashingbasics) · Easy · Walkthrough

## Why it matters
Hashing underpins password storage and file integrity. Knowing its properties helps choose the right tool for each job.

## Key concepts
- **Hash functions:** fixed-length output, one-way, avalanche effect; collisions.
- **Insecure password storage:** plaintext, weak encryption, fast unsalted hashes (shown by real breaches).
- **Secure storage:** salting and slow algorithms such as bcrypt, scrypt, Argon2, PBKDF2.
- **Recognising hash formats:** `$1$` MD5-crypt, `$2y$` bcrypt, `$6$` SHA-512-crypt, NTLM.
- **Integrity checking** with SHA-256 checksums and HMAC.

## Tools and commands
```bash
sha256sum file.iso
md5sum file
```

## Takeaways
- Hashing is not encryption: there is no key and no way back.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
