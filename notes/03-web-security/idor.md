# IDOR

**Room:** [IDOR](https://tryhackme.com/room/idor) · Easy · Walkthrough

## Why it matters
Insecure Direct Object Reference is one of the most common and impactful access control bugs: change an ID, see someone else's data.

## Key concepts
- The app uses a user-supplied identifier (ID in URL, body, cookie or API path) without checking that the user owns that object.
- IDs may be plain, encoded (Base64) or hashed (MD5 of a number), which only hides them.
- Unpredictable IDs (UUIDs) reduce guessing but do not fix the missing authorisation check.
- IDORs hide in API calls made by JavaScript, so watch the Network tab.

## Defender's perspective
- Enforce object-level authorisation on every request on the server.
- Log and alert on sequential access to many objects by one user.

## Takeaways
- Test with two accounts: can account A read or change account B's objects?

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
