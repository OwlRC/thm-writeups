# Introduction to Flask

**Room:** [Introduction to Flask](https://tryhackme.com/room/flask) · Easy · Walkthrough

## Why it matters
Flask is a lightweight Python web framework. Knowing how it works helps both building and testing Python web apps.

## Key concepts
- Routes, HTTP methods and templates (Jinja2).
- Passing user input into templates.
- **Server-Side Template Injection (SSTI):** user input evaluated by the template engine can lead to code execution.
- Debug mode should never run in production.

## Defender's perspective
- Pass user data as template variables, never build templates from user strings; disable debug mode.

## Takeaways
- If `{{7*7}}` renders as 49, the input is being evaluated as a template.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
