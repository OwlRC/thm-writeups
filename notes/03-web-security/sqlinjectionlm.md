# SQL Injection

**Room:** [SQL Injection](https://tryhackme.com/room/sqlinjectionlm) · Medium · Walkthrough  
**Also covers the updated room(s):** [SQL Injection Introduction](https://tryhackme.com/room/sqlinjectionintroduction)

## Why it matters
SQL injection lets an attacker change database queries, which can expose, modify or delete all data and sometimes lead to code execution.

## Key concepts
- **How it happens:** user input concatenated into a SQL query.
- **In-band:** error-based and UNION-based.
- **Blind:** authentication bypass, boolean-based, time-based.
- **Out-of-band:** data exfiltrated over another channel such as DNS.
- Enumerating databases, tables and columns through `information_schema`.

## Defender's perspective
- **Prepared statements / parameterised queries** are the fix. Also input validation, least-privilege DB accounts and escaping as a last resort.
- WAF logs and web logs with quotes, UNION and SLEEP in parameters are strong indicators.

## Takeaways
- Understand the manual techniques first; then tools like SQLMap make sense.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
