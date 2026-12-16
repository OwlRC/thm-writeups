# Operating System Security

**Room:** [Operating System Security](https://tryhackme.com/room/operatingsystemsecurity) · Easy · Walkthrough

## Why it matters
Operating systems sit between users and hardware, so their weaknesses (weak passwords, weak permissions, malicious programs) are among the most common attack paths.

## Key concepts
- Three common OS weaknesses: **authentication and weak passwords**, **weak file permissions**, **access to malicious programs** (trojans, ransomware).
- **Common weak passwords** appear in leaked lists such as rockyou.txt.
- **Principle of least privilege** for file permissions.
- **SSH authentication** and why reused or default credentials are dangerous.
- **Privilege escalation:** moving from a normal user to root or Administrator by abusing misconfigurations.

## Tools and commands
```bash
ssh user@HOST         # remote login
sudo -l               # what can this user run as root?
history               # shell history can leak secrets
```

## Defender's perspective
- Enforce strong passwords and MFA, remove default accounts.
- Review sudo rules and file permissions regularly.
- Never type passwords on the command line where shell history records them.

## Takeaways
- Most OS compromises are configuration problems, not exotic exploits.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
