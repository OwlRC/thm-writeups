# Subdomain Enumeration

**Room:** [Subdomain Enumeration](https://tryhackme.com/room/subdomainenumeration) · Easy · Walkthrough

## Why it matters
Subdomains expand the attack surface. Forgotten dev, staging or test subdomains are frequently less secure.

## Key concepts
- **Certificate Transparency logs** (crt.sh) list certificates issued for a domain.
- **Search engines** with `site:*.domain.com -site:www.domain.com`.
- **DNS brute force** with tools like dnsrecon.
- **Automated OSINT** with Sublist3r.
- **Virtual hosts:** multiple sites on one IP, found by fuzzing the Host header.

## Tools and commands
```bash
ffuf -w subdomains.txt -H "Host: FUZZ.example.com" -u http://IP -fs SIZE
```

## Defender's perspective
- Keep an inventory of subdomains; decommission unused ones and their DNS records to avoid subdomain takeover.

## Takeaways
- CT logs are a quick, passive first step for any domain.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
