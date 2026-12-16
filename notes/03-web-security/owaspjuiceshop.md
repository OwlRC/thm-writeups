# OWASP Juice Shop

**Room:** [OWASP Juice Shop](https://tryhackme.com/room/owaspjuiceshop) · Easy · Walkthrough

## Why it matters
OWASP Juice Shop is a deliberately vulnerable web shop that demonstrates the OWASP Top 10 in one realistic application.

## Key concepts
- Mapping an app with Burp Suite before attacking.
- **Injection** (SQL injection in login).
- **Broken authentication** (weak passwords, password reset weaknesses).
- **Sensitive data exposure** (exposed files and backups).
- **Broken access control** (admin pages, other users' baskets).
- **XSS** (DOM-based, reflected and persistent).

## Defender's perspective
- Parameterised queries, strong authentication, server-side authorisation, output encoding and removing exposed files address most of the issues shown.

## Takeaways
- Juice Shop can be run locally in Docker. It is a good, legal home lab target to practise and document fixes.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
