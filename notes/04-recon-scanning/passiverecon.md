# Passive Reconnaissance

**Room:** [Passive Reconnaissance](https://tryhackme.com/room/passiverecon) · Easy · Walkthrough

## Why it matters
Passive reconnaissance gathers information about a target without touching its systems. It is legal, quiet and often reveals a lot.

## Key concepts
- **Passive vs active recon.**
- **WHOIS:** registrar, registration dates, name servers, sometimes contacts.
- **DNS lookups:** nslookup and dig for A, MX, TXT and NS records.
- **DNSDumpster:** maps subdomains and DNS records visually.
- **Shodan:** search engine for internet-connected devices and their banners.

## Tools and commands
```bash
whois example.com
nslookup -type=MX example.com
dig example.com TXT
```

## Defender's perspective
- Know what your organisation exposes publicly: run the same lookups against your own domains and check Shodan for your IP ranges.

## Takeaways
- Recon is the most important phase. Gaps here mean missed attack surface later.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
