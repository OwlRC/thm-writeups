# Offensive Security Intro

**Room:** [Offensive Security Intro](https://tryhackme.com/room/offensivesecurityintro) · Easy · Walkthrough

## Why it matters
Shows the attacker's mindset in a safe, legal environment: enumerate a web application, find something that should not be exposed, and use it.

## Key concepts
- **Offensive security** means breaking into systems with permission to find weaknesses first.
- **Directory brute forcing:** web servers often expose paths that are not linked from the main site.
- **Gobuster** checks a wordlist of common paths against a site and reports which exist.

## Tools and commands
```bash
gobuster dir -u http://TARGET -w /usr/share/wordlists/dirb/common.txt
```

## Defender's perspective
- Do not rely on "nobody knows the URL". Hidden admin and test pages must still require authentication.
- Watch web logs for bursts of 404s from one source, the signature of directory brute forcing.

## Takeaways
- Enumeration is most of the work. The more you know about the target, the easier the next step.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
