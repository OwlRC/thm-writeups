# Public Key Cryptography Basics

**Room:** [Public Key Cryptography Basics](https://tryhackme.com/room/publickeycrypto) · Easy · Walkthrough

## Why it matters
Asymmetric cryptography makes secure communication with strangers possible: HTTPS, SSH, email signing and code signing.

## Key concepts
- **RSA:** based on factoring large primes; public key encrypts, private key decrypts.
- **Diffie-Hellman:** agree on a shared secret over an insecure channel.
- **SSH keys:** key generation, authorized_keys, passphrases.
- **Digital signatures and certificates:** prove authenticity; certificate authorities and chains of trust.
- **PGP/GPG** for email and file encryption and signing.

## Tools and commands
```bash
ssh-keygen -t ed25519
gpg --import key.asc; gpg --decrypt file.gpg
```

## Takeaways
- Protect private keys like passwords; use passphrases.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
