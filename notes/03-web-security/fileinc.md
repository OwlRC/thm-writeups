# File Inclusion

**Room:** [File Inclusion](https://tryhackme.com/room/fileinc) · Medium · Walkthrough

## Why it matters
File inclusion flaws let an attacker read sensitive files or, in some cases, execute code on the server.

## Key concepts
- **Path traversal:** `../` sequences escape the intended directory.
- **Local File Inclusion (LFI):** server includes a local file chosen by the user.
- **Remote File Inclusion (RFI):** server includes a remote file, leading to remote code execution.
- **Filter bypasses:** encoding, null bytes in old PHP versions, nested traversal sequences, forced extensions.
- Interesting targets: `/etc/passwd`, configuration files, logs (log poisoning).

## Defender's perspective
- Map user choices to a fixed allow list of files; disable `allow_url_include`; keep software updated; run the web server with least privilege.

## Takeaways
- Any parameter that looks like a filename or path deserves a traversal test.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
