# Nmap Basic Port Scans

**Room:** [Nmap Basic Port Scans](https://tryhackme.com/room/nmap02) · Easy · Walkthrough

## Why it matters
The core port scan types and what each reveals.

## Key concepts
- **TCP flags:** SYN, ACK, RST, FIN, PSH, URG.
- **Connect scan (-sT):** full handshake, used without root.
- **SYN scan (-sS):** half-open, default with root, quieter and faster.
- **UDP scan (-sU):** slow; no reply means open|filtered, ICMP port unreachable means closed.
- **Port states:** open, closed, filtered, unfiltered, open|filtered, closed|filtered.
- **Scope and performance:** -p, -F, --top-ports, -T, --min-rate, --max-retries.

## Takeaways
- Never skip UDP entirely. DNS, SNMP and TFTP live there.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
