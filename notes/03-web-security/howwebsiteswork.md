# How Websites Work

**Room:** [How Websites Work](https://tryhackme.com/room/howwebsiteswork) · Easy · Walkthrough

## Why it matters
To secure or test a website you first need to know how it is built: what runs in the browser and what runs on the server.

## Key concepts
- **Front end:** HTML (structure), CSS (style), JavaScript (behaviour), all visible to the user.
- **Back end:** server-side code and databases the user cannot see directly.
- **Sensitive data exposure:** secrets left in page source or comments.
- **HTML injection:** unsanitised user input rendered as HTML.

## Defender's perspective
- Never leave credentials, internal URLs or debug notes in client-side code.
- Treat all user input as untrusted and encode output.

## Takeaways
- "View source" is the first and cheapest test of any web page.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
