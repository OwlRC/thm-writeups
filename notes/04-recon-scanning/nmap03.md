# Nmap Advanced Port Scans

**Room:** [Nmap Advanced Port Scans](https://tryhackme.com/room/nmap03) · Medium · Walkthrough

## Why it matters
Advanced scan types help map firewall rules and evade simple defences.

## Key concepts
- **NULL, FIN and Xmas scans:** unusual flag combinations; closed ports reply RST.
- **Maimon scan.**
- **ACK and Window scans:** map which ports a firewall filters.
- **Custom flags** with --scanflags.
- **Spoofing and decoys** (-S, -D) to hide the real scanner.
- **Fragmentation** (-f) to evade simple packet filters.
- **Idle/zombie scan** (-sI) using a third host's IP ID.
- **--reason, -v, -d** for detail.

## Defender's perspective
- Stateful firewalls and modern IDS see through most of these tricks; they mostly work against stateless filters.

## Takeaways
- ACK scans are a neat way to learn firewall rules, not open ports.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
