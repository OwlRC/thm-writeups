# Nmap Post Port Scans

**Room:** [Nmap Post Port Scans](https://tryhackme.com/room/nmap04) · Medium · Walkthrough

## Why it matters
After finding open ports, Nmap can identify services, guess the OS, run scripts and save results.

## Key concepts
- **Service detection** (-sV) and intensity.
- **OS detection** (-O) and traceroute (--traceroute).
- **NSE scripts:** --script=default (-sC), specific scripts, categories.
- **Output formats** for reports and other tools.

## Tools and commands
```bash
nmap -sV -sC -O TARGET -oA results
nmap --script "http-*" -p 80 TARGET
```

## Takeaways
- -sC -sV is the go-to combination for a first look at a host.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
