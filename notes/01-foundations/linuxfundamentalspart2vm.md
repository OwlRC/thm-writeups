# Linux Fundamentals Part 2

**Room:** [Linux Fundamentals Part 2](https://tryhackme.com/room/linuxfundamentalspart2vm) · Info · Walkthrough

## Why it matters
Builds on part 1 with remote access, flags and switches, permissions and the key system directories. Permissions in particular underpin Linux security.

## Key concepts
- **SSH** for secure remote login.
- **Flags and switches** change command behaviour; `man` and `--help` document them.
- **File management:** touch, mkdir, cp, mv, rm, file.
- **Permissions:** read, write, execute for user, group and others; `su` to switch user.
- **Key directories:** `/etc` (configuration, including passwd and shadow), `/var` (logs, variable data), `/root` (root's home), `/tmp` (world-writable temp space).

## Tools and commands
```bash
ssh user@IP
ls -la                 # long listing including hidden files
chmod 640 file         # rw for owner, r for group, none for others
chown user:group file
su otheruser
man ls
```

## Defender's perspective
- World-writable files and directories are a privilege escalation risk.
- `/var/log` is where you look first after an incident.

## Takeaways
- Read permission strings fluently: `-rwxr-x---` means owner rwx, group r-x, others none.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
