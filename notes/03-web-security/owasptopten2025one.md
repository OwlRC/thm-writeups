# OWASP Top 10 2025: IAAA Failures

**Room:** [OWASP Top 10 2025: IAAA Failures](https://tryhackme.com/room/owasptopten2025one) · Easy · Walkthrough

## Why it matters
Part one of the OWASP Top 10 2025 rooms, framed around the IAAA model: Identification, Authentication, Authorisation and Accountability.

## Key concepts
- **A01 Broken Access Control:** users act outside their permissions (IDOR, privilege escalation, missing function-level checks).
- **A07 Authentication Failures:** weak passwords, credential stuffing, poor session handling, missing MFA.
- **A09 Security Logging and Alerting Failures:** attacks go unnoticed because events are not logged, monitored or alerted on.
- IAAA: who are you, prove it, what are you allowed to do, and can we trace what you did.

## Defender's perspective
- Deny by default, enforce MFA, log authentication and authorisation events and alert on anomalies.

## Takeaways
- Accountability (logging) is part of security, not an afterthought.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
