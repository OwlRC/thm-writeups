# Web Server Attacks - I

**Room:** [Web Server Attacks - I](https://tryhackme.com/room/webserverattacks) · Medium · Walkthrough

## Why it matters
Web server misconfiguration is often easier to exploit than the application itself.

## Key concepts
- **Fingerprinting** Apache, Nginx, Node.js and Python HTTP servers from headers, error pages and behaviour.
- **Common misconfigurations:** directory listing, exposed config and backup files, default pages, verbose errors, misconfigured aliases leading to path traversal, unsafe HTTP methods.
- Scanning with Nikto and enumerating with Gobuster and curl.

## Defender's perspective
- Disable directory listing and unused modules, remove defaults and backups, hide version banners, review alias and proxy rules.

## Takeaways
- Hardening guides (CIS Benchmarks) for each server prevent most of these findings.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
