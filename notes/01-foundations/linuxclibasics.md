# Linux CLI Basics

**Room:** [Linux CLI Basics](https://tryhackme.com/room/linuxclibasics) · Easy · Walkthrough

## Why it matters
A refreshed introduction to the Linux command line: navigating, reading files and getting help without a GUI.

## Key concepts
- The prompt shows user, host and current directory.
- Absolute paths start at `/`; relative paths start from the current directory. `.` is here, `..` is the parent, `~` is home.
- Hidden files start with a dot.
- Built-in help: `man`, `--help`, `whatis`.

## Tools and commands
```bash
pwd; ls -la; cd ~; cd ..
cat file; less file; head -n 20 file; tail -f /var/log/syslog
mkdir dir; touch file; cp a b; mv a b; rm file
```

## Takeaways
- `tail -f` on a log file while reproducing a problem is a fast troubleshooting habit.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
