# The CIA Triad

**Room:** [The CIA Triad](https://tryhackme.com/room/theciatriad) · Easy · Walkthrough

## Why it matters
A focused look at Confidentiality, Integrity and Availability, the lens used to classify any security incident or control.

## Key concepts
- **Confidentiality:** only authorised people see data. Controls: encryption, access control, MFA, data classification.
- **Integrity:** data is accurate and unaltered. Controls: hashing, digital signatures, version control, input validation, audit logs.
- **Availability:** systems and data are there when needed. Controls: backups, redundancy, patching, DDoS protection, capacity planning.
- **Trade-offs:** strong confidentiality controls can reduce availability; a good design balances all three for the business.

## Real-world mapping
- Ransomware hits availability (and often confidentiality through data theft).
- A tampered invoice is an integrity failure.
- A leaked customer database is a confidentiality failure.

## Takeaways
- When writing up any incident, state which part of the triad was affected. It makes impact clear to non-technical readers.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
