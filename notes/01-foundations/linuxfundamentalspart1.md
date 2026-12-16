# Linux Fundamentals Part 1

**Room:** [Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1) · Info · Walkthrough

## Why it matters
Most servers, network appliances and security tools run Linux. Being comfortable in a terminal is a baseline skill for both IT support and security roles.

## Key concepts
- Linux history and distributions (Ubuntu, Debian, Kali, CentOS/RHEL).
- The shell runs commands; the filesystem is a single tree starting at `/`.
- Searching for files by name and searching inside files for text.
- Shell operators chain and redirect commands.

## Tools and commands
```bash
echo "text"          # print text
whoami               # current user
ls, cd, cat, pwd     # list, change dir, read file, print working dir
find / -name "*.log" 2>/dev/null   # search by name, hide errors
grep "pattern" file  # search inside a file
cmd1 && cmd2         # run cmd2 only if cmd1 succeeds
cmd &                # run in background
cmd > file           # overwrite file with output
cmd >> file          # append output to file
```

## Takeaways
- `find` and `grep` are the two commands you will reach for most during troubleshooting and investigations.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
