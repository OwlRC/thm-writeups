# SQLMAP

**Room:** [SQLMAP](https://tryhackme.com/room/sqlmap) · Easy · Walkthrough

## Why it matters
SQLMap automates detection and exploitation of SQL injection, which speeds up confirmation and shows the full impact of a finding.

## Key concepts
- Testing GET and POST parameters, or a saved Burp request with `-r`.
- Enumerating databases, tables and columns.
- Risk and level settings to control how aggressive tests are.

## Tools and commands
```bash
sqlmap -u "http://TARGET/page.php?id=1" --dbs
sqlmap -r request.txt --batch -D DB --tables
```

## Defender's perspective
- SQLMap's default User-Agent and request patterns are noisy and easy to detect in logs.

## Takeaways
- Use automation only on authorised targets and only after understanding the manual technique.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
