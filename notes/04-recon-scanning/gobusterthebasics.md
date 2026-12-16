# Gobuster: The Basics

**Room:** [Gobuster: The Basics](https://tryhackme.com/room/gobusterthebasics) · Easy · Walkthrough

## Why it matters
Gobuster is a fast enumeration tool for directories, files, DNS subdomains and virtual hosts.

## Key concepts
- **dir mode:** brute force paths; -x for extensions; status code filtering.
- **dns mode:** brute force subdomains via DNS.
- **vhost mode:** brute force virtual hosts via the Host header.
- Choosing the right wordlist (SecLists) matters more than speed.

## Tools and commands
```bash
gobuster dir -u http://TARGET -w wordlist.txt -x php,html,txt -t 50
gobuster dns -d example.com -w subdomains.txt
gobuster vhost -u http://example.com -w subdomains.txt --append-domain
```

## Takeaways
- Tune threads and wordlists to the target; noisy scans get blocked.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
