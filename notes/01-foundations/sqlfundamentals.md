# SQL Fundamentals

**Room:** [SQL Fundamentals](https://tryhackme.com/room/sqlfundamentals) · Easy · Walkthrough

## Why it matters
Databases hold the data attackers want. Knowing SQL is needed to administer them, to query logs in many SIEMs, and to understand SQL injection.

## Key concepts
- **Databases:** relational (tables, rows, columns, primary/foreign keys) vs non-relational.
- **SQL statements:** CREATE, INSERT, SELECT, UPDATE, DELETE.
- **Clauses:** WHERE, ORDER BY, GROUP BY, LIKE, DISTINCT, LIMIT.
- **Operators:** AND, OR, NOT, BETWEEN, comparison operators.
- **Functions:** COUNT, SUM, MAX, MIN, CONCAT, LENGTH.

## Example
```sql
SELECT username, last_login FROM users WHERE role = 'admin' ORDER BY last_login DESC;
```

## Takeaways
- SQL fluency helps with both database work and log analysis.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
