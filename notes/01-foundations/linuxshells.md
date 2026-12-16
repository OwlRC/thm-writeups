# Linux Shells

**Room:** [Linux Shells](https://tryhackme.com/room/linuxshells) · Easy · Walkthrough

## Why it matters
Explains what a shell is, the differences between common shells, and how to automate tasks with shell scripts.

## Key concepts
- **Shells:** sh, Bash (default on most distros), Zsh, Fish. Each has different features like tab completion and history.
- `echo $SHELL` and `cat /etc/shells` show the current and available shells.
- **Shell scripting:** a shebang line (`#!/bin/bash`), variables, loops, conditionals, and comments.
- Scripts must be executable (`chmod +x`).

## Example
```bash
#!/bin/bash
# check whether a user exists
read -p "Username: " u
if id "$u" &>/dev/null; then echo "$u exists"; else echo "$u not found"; fi
```

## Defender's perspective
- Shell history files (`~/.bash_history`) are useful evidence, and attackers often clear them.

## Takeaways
- Small Bash scripts save hours of repetitive admin work, for example user audits or log checks.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
