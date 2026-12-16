# Data Encoding

**Room:** [Data Encoding](https://tryhackme.com/room/dataencoding) · Easy · Walkthrough

## Why it matters
Encoding determines how characters become bytes. Mismatched or abused encodings cause bugs and enable attacks such as filter bypasses.

## Key concepts
- **ASCII:** 7-bit English characters.
- **Unicode** and its encodings: **UTF-8** (variable length, web default), UTF-16, UTF-32.
- **Encoding is not encryption:** Base64, URL encoding and hex are reversible by anyone.

## Defender's perspective
- Attackers use encoding (Base64 PowerShell, URL-encoded payloads) to slip past simple filters. Decode before judging.

## Takeaways
- If it ends in `=` and uses only A-Z, a-z, 0-9, + and /, try Base64 first.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
