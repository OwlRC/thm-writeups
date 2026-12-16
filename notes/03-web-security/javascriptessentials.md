# JavaScript Essentials

**Room:** [JavaScript Essentials](https://tryhackme.com/room/javascriptessentials) · Easy · Walkthrough

## Why it matters
JavaScript makes pages interactive and is also the vehicle for client-side attacks. Understanding it helps spot insecure client-side logic.

## Key concepts
- Variables, data types, functions, loops and conditionals.
- Running JS in the browser console and in HTML `<script>` tags, inline or external.
- **Dialog functions** (alert, prompt, confirm).
- **Minification and obfuscation:** make code smaller or harder to read, but do not secure it.
- **Bad practices:** secrets or validation only on the client side.

## Defender's perspective
- Anything in client-side JS can be read and changed by the user. Validate on the server.
- Use vetted libraries and keep them updated.

## Takeaways
- Obfuscation is not security. Deobfuscators and dev tools undo it quickly.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
