# Linux Fundamentals Part 3

**Room:** [Linux Fundamentals Part 3](https://tryhackme.com/room/linuxfundamentalspart3) · Info · Walkthrough

## Why it matters
Practical utilities that admins and attackers use daily: editors, file transfer, processes, scheduled tasks, packages and logs.

## Key concepts
- **Text editors:** nano and vim.
- **File transfer:** wget to download, scp to copy over SSH, a quick Python web server to share files.
- **Processes:** ps, top, kill, and systemd services with systemctl.
- **Automation:** cron jobs and the crontab format.
- **Package management:** apt, repositories and GPG keys.
- **Logs:** `/var/log` holds web server, auth and system logs.

## Tools and commands
```bash
wget URL
scp file user@host:/path
python3 -m http.server 8000
ps aux; top; kill PID
systemctl status|start|stop|enable SERVICE
crontab -e      # min hour dom mon dow command
apt update && apt install PACKAGE
```

## Defender's perspective
- Cron jobs and systemd services are common persistence locations. Review them during an investigation.
- Auth logs (`/var/log/auth.log`) show SSH logins and sudo use.

## Takeaways
- Knowing where persistence hides (cron, services, startup scripts) is as useful for defence as for attack.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
