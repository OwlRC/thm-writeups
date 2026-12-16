# Introduction to Wordlists

**Room:** [Introduction to Wordlists](https://tryhackme.com/room/introductiontowordlists) · Easy · Walkthrough

## Why it matters
Generic wordlists miss passwords based on a company's own terms. Custom wordlists from OSINT are far more effective in authorised tests.

## Key concepts
- **Wordlist types:** passwords, usernames, directories, subdomains (SecLists).
- **OSINT for custom lists:** company website, staff names, products, local terms.
- **CeWL** scrapes a website into a wordlist; **Crunch** generates pattern-based lists.
- Cleaning, sorting and deduplicating wordlists.
- Using lists with Hydra and ffuf.

## Tools and commands
```bash
cewl -d 2 -m 5 -w words.txt https://example.com
crunch 8 8 -t Company%% -o list.txt
sort -u words.txt -o words.txt
```

## Defender's perspective
- Ban company names, products and seasons in passwords (custom banned password lists in Entra ID or similar).

## Takeaways
- Targeted lists beat huge lists.

---
*Learning notes by Felipe Melo (OwlRC). No flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. [Back to index](../../README.md)*
