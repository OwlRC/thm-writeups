# Networking Secure Protocols

**Room:** [Networking Secure Protocols](https://tryhackme.com/room/networkingsecureprotocols) · Easy · Walkthrough

## Why it matters
How TLS, SSH and VPNs protect traffic in transit, and how to inspect encrypted traffic during analysis when you hold the keys.

## Key concepts
- **TLS:** handshake, certificates, certificate authorities, and its use in HTTPS, SMTPS, POP3S and IMAPS.
- **SSH:** encrypted remote access, key-based authentication, tunnelling.
- **SFTP and FTPS** as secure file transfer options.
- **VPN:** encrypted tunnels between sites or remote users and the corporate network.
- **Decrypting TLS in Wireshark** using a key log file for analysis.

## Defender's perspective
- Expired or self-signed certificates and old TLS versions are common audit findings.

## Takeaways
- Replace every cleartext protocol with its secure counterpart.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
