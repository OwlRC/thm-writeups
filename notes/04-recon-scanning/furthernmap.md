# Nmap

**Room:** [Nmap](https://tryhackme.com/room/furthernmap) · Easy · Walkthrough

## Why it matters
Nmap is the standard network scanner used by admins, testers and defenders to see what is listening on a network.

## Key concepts
- **Scan types:** TCP connect (-sT), SYN "half-open" (-sS), UDP (-sU), NULL/FIN/Xmas (-sN/-sF/-sX) for firewall evasion, ping sweeps (-sn).
- **Switches:** -p, -p-, -sV (versions), -O (OS), -A (aggressive), -T0 to -T5 timing, -oA output.
- **Nmap Scripting Engine (NSE):** categories such as safe, default, vuln, auth, brute; scripts in `/usr/share/nmap/scripts`.
- **Firewall evasion:** -Pn (skip host discovery), fragmentation, decoys, source port and data length tricks.

## Tools and commands
```bash
nmap -sS -sV -p- -T4 TARGET -oA scan
nmap --script=vuln TARGET
nmap -sn 192.168.1.0/24
```

## Defender's perspective
- SYN scans and NSE vuln scripts are noisy. IDS rules and firewall logs can catch them.

## Takeaways
- Scan your own network regularly to know what is exposed before someone else does.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
