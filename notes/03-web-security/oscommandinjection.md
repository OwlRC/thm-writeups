# Command Injection

**Room:** [Command Injection](https://tryhackme.com/room/oscommandinjection) · Easy · Walkthrough

## Why it matters
Command injection lets an attacker run operating system commands through a vulnerable app, often giving full server control.

## Key concepts
- Apps that pass user input to system shells (system(), exec(), shell_exec(), backticks).
- **Shell metacharacters:** `;`, `&&`, `|`, `$( )`, backticks.
- **Blind vs verbose** command injection; detecting blind injection with time delays or out-of-band callbacks.
- Useful harmless test commands: whoami, id, hostname, ping.

## Defender's perspective
- Avoid calling the shell at all; use language APIs. If unavoidable, use allow lists and pass arguments as arrays, not strings.

## Takeaways
- Look for features that obviously touch the OS: ping tools, file converters, DNS lookups.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
