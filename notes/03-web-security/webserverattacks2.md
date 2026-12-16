# Web Server Attacks - II

**Room:** [Web Server Attacks - II](https://tryhackme.com/room/webserverattacks2) · Medium · Walkthrough

## Why it matters
Continues web server attacks with a focus on Microsoft IIS and automated detection.

## Key concepts
- **IIS fingerprinting** from headers and behaviour.
- **Tilde (short filename) enumeration:** legacy 8.3 filenames leak partial names of hidden files.
- **WebDAV:** misconfigured write access can allow uploading executable content.
- **Automation:** scanners and NSE scripts to detect these issues.
- Defensive monitoring of IIS logs.

## Defender's perspective
- Disable 8.3 name creation, disable WebDAV unless needed, restrict HTTP methods, and monitor IIS logs for PUT/PROPFIND requests.

## Takeaways
- Legacy features kept for compatibility are frequent sources of exposure.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
