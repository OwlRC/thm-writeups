# DNS in Detail

**Room:** [DNS in Detail](https://tryhackme.com/room/dnsindetail) · Easy · Walkthrough

## Why it matters
DNS translates names to IP addresses. It is involved in nearly every connection, so it is central to troubleshooting, phishing analysis and threat detection.

## Key concepts
- **Domain hierarchy:** root, TLD (.com), second-level domain, subdomain.
- **Record types:** A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail server), TXT (verification, SPF, DMARC), NS, PTR.
- **Resolution path:** local cache, recursive resolver, root server, TLD server, authoritative server. TTL controls caching.

## Tools and commands
```bash
nslookup --type=MX example.com
dig example.com A
dig +short TXT example.com
```

## Defender's perspective
- DNS logs reveal malware beaconing and data exfiltration over DNS.
- SPF, DKIM and DMARC TXT records help stop email spoofing.

## Takeaways
- "It's always DNS" is a cliché because it is often true. Check resolution early when troubleshooting.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
