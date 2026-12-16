# Advanced SQL Injection

**Room:** [Advanced SQL Injection](https://tryhackme.com/room/advancedsqlinjection) · Medium · Walkthrough

## Why it matters
Goes beyond basic SQLi into second-order injection, filter evasion, out-of-band techniques and automation.

## Key concepts
- **Second-order SQLi:** input stored safely, then used unsafely in a later query.
- **Filter evasion:** character encoding, case variation, comments, no-space and no-quote techniques.
- **Out-of-band SQLi:** exfiltration through DNS or HTTP when responses are not visible.
- **HTTP header injection:** SQLi through headers like User-Agent that the app logs.
- **Stored procedures and XML/JSON fields** as injection points.
- Automation with SQLMap and similar tools.

## Defender's perspective
- Parameterise every query, including those built from stored data and headers. Deny lists alone fail against encoding tricks.

## Takeaways
- Every place data meets SQL is a potential injection point, not just form fields.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
