# Hydra

**Room:** [Hydra](https://tryhackme.com/room/hydra) · Easy · Walkthrough

## Why it matters
Hydra is a fast online password guessing tool. Seeing how easily weak passwords fall makes the case for strong policies and MFA.

## Key concepts
- Online brute forcing against services: SSH, FTP, HTTP forms and more.
- **HTTP POST form syntax:** path, parameters, and failure string.
- Wordlists such as rockyou.txt.

## Tools and commands
```bash
hydra -l user -P wordlist.txt ssh://TARGET
hydra -l user -P wordlist.txt TARGET http-post-form "/login:username=^USER^&password=^PASS^:F=incorrect"
```

## Defender's perspective
- Lockout, rate limiting, fail2ban, MFA, and alerting on many failures from one IP.

## Takeaways
- Online attacks are slow and noisy. Rate limiting makes them impractical.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
