# Nmap Live Host Discovery

**Room:** [Nmap Live Host Discovery](https://tryhackme.com/room/nmap01) · Medium · Walkthrough

## Why it matters
Before scanning ports you must know which hosts are alive. This room explains how Nmap discovers live hosts at each network layer.

## Key concepts
- **Specifying targets:** lists, ranges, CIDR, input files; `-sL` to list without scanning.
- **ARP discovery** on the local subnet (most reliable, layer 2).
- **ICMP:** echo (-PE), timestamp (-PP), address mask (-PM).
- **TCP/UDP ping:** SYN (-PS), ACK (-PA), UDP (-PU).
- **Reverse DNS** lookups (-n to disable, -R to force).

## Takeaways
- If ICMP is blocked, TCP pings to common ports often still find live hosts.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
