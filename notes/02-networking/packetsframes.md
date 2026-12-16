# Packets & Frames

**Room:** [Packets & Frames](https://tryhackme.com/room/packetsframes) · Info · Walkthrough

## Why it matters
Data travels as packets (layer 3) and frames (layer 2). Understanding headers and the TCP handshake is required to read packet captures.

## Key concepts
- **Packets vs frames.**
- **IP header fields:** TTL, checksum, source and destination address.
- **TCP:** connection-oriented, reliable. Three-way handshake SYN, SYN/ACK, ACK; teardown with FIN; RST for abrupt resets.
- **UDP:** connectionless and fast, no guarantees (DNS, streaming, VoIP).
- **Ports:** 0-65535; well-known ports such as 21 FTP, 22 SSH, 25 SMTP, 53 DNS, 80 HTTP, 443 HTTPS, 445 SMB, 3389 RDP.

## Takeaways
- Port scans abuse the handshake (for example half-open SYN scans), so knowing the handshake explains scanner output and IDS alerts.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
