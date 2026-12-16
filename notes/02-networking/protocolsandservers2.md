# Protocols and Servers 2

**Room:** [Protocols and Servers 2](https://tryhackme.com/room/protocolsandservers2) · Medium · Walkthrough

## Why it matters
How the protocols from part 1 are attacked, and how to secure them.

## Key concepts
- **Sniffing attacks:** capturing cleartext credentials with Wireshark or tcpdump.
- **Man-in-the-middle (MITM):** intercepting or altering traffic, for example with ARP spoofing.
- **TLS:** adds confidentiality and integrity, giving HTTPS, FTPS, SMTPS, POP3S, IMAPS.
- **SSH:** secure remote access and file transfer (scp, sftp).
- **Password attacks:** online guessing with Hydra; mitigated by strong passwords, lockout, MFA and rate limiting.

## Defender's perspective
- Disable cleartext protocols, enforce TLS, use key-based SSH and MFA, and monitor for repeated authentication failures.

## Takeaways
- Encryption in transit plus strong authentication defeats most of the attacks shown.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
