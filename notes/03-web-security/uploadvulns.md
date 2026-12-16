# Upload Vulnerabilities

**Room:** [Upload Vulnerabilities](https://tryhackme.com/room/uploadvulns) · Easy · Walkthrough

## Why it matters
File upload features can let attackers place web shells or malicious files on a server.

## Key concepts
- **Overwriting existing files.**
- **Remote code execution** through uploaded scripts (web shells, reverse shells).
- **Filters and bypasses:** client-side filtering (trivial to bypass), extension deny/allow lists, MIME type checks, magic number checks.
- Enumerating where uploaded files are stored.

## Defender's perspective
- Validate on the server with allow lists, rename files, store outside the web root, strip execute permissions, check content, scan uploads.

## Takeaways
- Client-side validation is a UX feature, not a security control.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
