# Authentication Bypass

**Room:** [Authentication Bypass](https://tryhackme.com/room/authenticationbypass) · Easy · Walkthrough  
**Also covers the updated room(s):** [Broken Authentication](https://tryhackme.com/room/brokenauthentication)

## Why it matters
Login and account recovery are the front door of most applications. Weaknesses here lead directly to account takeover.

## Key concepts
- **Username enumeration:** different error messages reveal valid usernames.
- **Brute force** with a list of valid usernames.
- **Logic flaws:** for example a password reset that trusts user-controlled parameters for where the reset email goes.
- **Cookie tampering:** plaintext, hashed or encoded cookie values that control identity or privileges.

## Tools
- ffuf for enumeration and brute forcing; curl for crafting requests; CrackStation for weak hashes.

## Defender's perspective
- Use generic error messages, rate limit and lock out, sign or encrypt session data server-side, and never trust a client-supplied role.

## Takeaways
- Authentication bugs are often logic bugs. Read the flow, do not just fuzz it.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
