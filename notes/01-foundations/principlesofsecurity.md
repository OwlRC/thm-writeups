# Principles of Security

**Room:** [Principles of Security](https://tryhackme.com/room/principlesofsecurity) · Info · Walkthrough

## Why it matters
The core models every security decision is measured against: the CIA triad, privilege models, threat modelling and incident response.

## Key concepts
- **CIA triad:** Confidentiality, Integrity, Availability. Extended by authenticity and non-repudiation.
- **Principle of least privilege:** give users and services only the access they need.
- **Privileged Identity Management (PIM) / Privileged Access Management (PAM):** controlling and auditing powerful accounts.
- **Security models:** Bell-LaPadula (no read up, no write down, protects confidentiality), Biba (no read down, no write up, protects integrity), Clark-Wilson (integrity through well-formed transactions).
- **Defence in depth:** multiple layers so one failure is not a breach.
- **ISO 27001:** the international standard for an information security management system.
- **Threat modelling:** STRIDE, PASTA; identify threats, then design mitigations.
- **Incident response phases:** preparation, identification, containment, eradication, recovery, lessons learned.
- **Zero trust vs trust but verify.**

## Takeaways
- Every control maps back to protecting C, I or A.
- Least privilege is the single most useful habit for an admin.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
