# OWASP API Security Top 10 - 1

**Room:** [OWASP API Security Top 10 - 1](https://tryhackme.com/room/owaspapisecuritytop105w) · Medium · Walkthrough

## Why it matters
APIs now carry most application traffic. The OWASP API Security Top 10 lists the risks specific to them.

## Key concepts
- **Broken Object Level Authorization (BOLA):** API version of IDOR.
- **Broken User Authentication.**
- **Excessive Data Exposure:** API returns more fields than the client needs.
- **Lack of Resources and Rate Limiting.**
- **Broken Function Level Authorization:** normal users reach admin endpoints.
- Testing APIs with Postman and curl.

## Defender's perspective
- Object and function-level authorisation on every endpoint, response filtering on the server, rate limiting and API inventory.

## Takeaways
- Read the raw API response, not just what the UI shows. Extra fields often leak data.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
