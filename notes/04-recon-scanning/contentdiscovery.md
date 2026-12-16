# Content Discovery

**Room:** [Content Discovery](https://tryhackme.com/room/contentdiscovery) · Easy · Walkthrough  
**Also covers the updated room(s):** [Content Discovery](https://tryhackme.com/room/contentdiscoveryx)

## Why it matters
Hidden files, directories and admin pages are a common source of vulnerabilities. Content discovery finds them.

## Key concepts
- **Manual:** robots.txt, sitemap.xml, favicon hashes (identify frameworks), HTTP headers, framework documentation for default paths.
- **OSINT:** Google dorking (`site:`, `inurl:`, `filetype:`, `intitle:`), Wappalyzer, Wayback Machine, GitHub repositories, exposed S3 buckets.
- **Automated:** wordlist-based brute forcing with ffuf, dirb and Gobuster.

## Tools and commands
```bash
ffuf -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -u http://TARGET/FUZZ
gobuster dir -u http://TARGET -w wordlist.txt -x php,txt,bak
```

## Defender's perspective
- robots.txt is public. Never use it to "hide" sensitive paths.
- Remove backups and old files from the web root; check public buckets and repos for leaked secrets.

## Takeaways
- Combine manual, OSINT and automated discovery. Each finds things the others miss.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
