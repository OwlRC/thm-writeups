# Intro to SSRF

**Room:** [Intro to SSRF](https://tryhackme.com/room/ssrfqi) · Easy · Walkthrough

## Why it matters
Server-Side Request Forgery makes the server send requests on the attacker's behalf, often reaching internal services or cloud metadata endpoints.

## Key concepts
- **Regular vs blind SSRF.**
- **Where to look:** full URLs in parameters, partial paths, hidden form fields, webhooks, file import from URL, PDF generators.
- **Defeating weak defences:** deny lists bypassed with alternate IP formats, DNS names pointing to internal IPs, or open redirects; allow lists bypassed with crafted subdomains.
- **Cloud metadata** (169.254.169.254) can leak credentials.

## Defender's perspective
- Strict allow lists on destinations, block internal and metadata ranges at the network layer, use IMDSv2 in AWS, disable unneeded URL schemes.

## Takeaways
- Any feature that fetches a URL server-side is an SSRF candidate.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
