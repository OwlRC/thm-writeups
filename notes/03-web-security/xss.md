# Intro to Cross-site Scripting

**Room:** [Intro to Cross-site Scripting](https://tryhackme.com/room/xss) · Easy · Walkthrough  
**Also covers the updated room(s):** [XSS Introduction](https://tryhackme.com/room/xssintroduction)

## Why it matters
Cross-site scripting lets an attacker run JavaScript in other users' browsers, leading to session theft, account takeover and defacement.

## Key concepts
- **Reflected XSS:** payload in the request is echoed in the response.
- **Stored XSS:** payload saved in the database and served to every visitor.
- **DOM-based XSS:** client-side JS writes untrusted data into the page.
- **Blind XSS:** payload fires somewhere you cannot see, such as an admin panel. Tools like XSS Hunter detect it.
- **Context matters:** breaking out of HTML tags, attributes or JS strings needs different payloads.
- **Impact:** cookie stealing, keylogging, business logic abuse.

## Defender's perspective
- Context-aware output encoding, input validation, Content-Security-Policy, HttpOnly cookies, and frameworks that escape by default.

## Takeaways
- If user input appears in the page, find which context it lands in before testing.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
