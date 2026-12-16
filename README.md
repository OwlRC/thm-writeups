<h1 align="center">TryHackMe Learning Notes</h1>

<p align="center">
  <strong>Felipe Melo</strong> · known in the community as <strong>OwlRC</strong><br>
  Cybersecurity student at WGU · CompTIA A+ | Network+ | CIOS<br>
  <a href="https://tryhackme.com/p/OwlRC">TryHackMe profile</a> ·
  <a href="https://www.linkedin.com/in/fssmelo">LinkedIn</a> ·
  <a href="https://github.com/OwlRC">GitHub</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TryHackMe-Top_1%25-C11111?style=flat-square&logo=tryhackme&logoColor=white" alt="Top 1%">
  <img src="https://img.shields.io/badge/Rooms_completed-232-212C42?style=flat-square" alt="232 rooms">
  <img src="https://img.shields.io/badge/Learning_paths-7-212C42?style=flat-square" alt="7 paths">
  <img src="https://img.shields.io/badge/Certifications-SEC0_|_SEC1_|_AI1-2EA44F?style=flat-square" alt="SEC0, SEC1, AI1">
</p>

These are my study notes from TryHackMe: what each room taught, the concepts and tools behind it, how a defender would see it, and what I took away. I write them to make the knowledge stick and to have a reference I can come back to on the job.

> **No spoilers.** These notes contain no flags, answers or step-by-step solutions, in line with TryHackMe's write-up policy. Challenge rooms are covered only as "skills practised" notes.

## At a glance

| | |
|---|---|
| Rooms completed | 232 (221 notes; duplicates of updated rooms are merged) |
| Ranking | Top 1% of TryHackMe users |
| Badges | 35 |
| Longest streak | 94 days |
| Strongest skill areas | Penetration testing, red teaming, exploitation, security operations |
| Most used tools | Linux, Nmap, Burp Suite, Wireshark, Hydra, Gobuster, SQLMap |

## Certifications

| Certification | Issuer |
|---|---|
| **SEC0** · Pre Security | TryHackMe |
| **SEC1** · Cyber Security 101 | TryHackMe |
| **AI1** · AI Security | TryHackMe |

## Learning paths completed

| Path | Completed |
|---|---|
| AI Security | Jun 2026 |
| Cyber Security 101 | Apr 2026 |
| Advent of Cyber 2024 (event) | Jan 2025 |
| Web Fundamentals (legacy) | Nov 2024 |
| Jr Penetration Tester (legacy) | Oct 2024 |
| Introduction to Cyber Security | Feb 2024 |
| Pre Security (legacy) | Oct 2021 |

## How each note is organised

- **Why it matters:** where the topic shows up in real IT and security work.
- **Key concepts:** the ideas the room teaches, in my own words.
- **Tools and commands:** generic usage, never target-specific answers.
- **Defender's perspective:** how to detect, prevent or fix it.
- **Takeaways:** what I want to remember.

## Notes by topic

| Topic | Notes |
|---|---|
| Foundations | 34 |
| Networking | 14 |
| Web application security | 40 |
| Recon and vulnerability assessment | 17 |
| Pentest methodology and privilege escalation | 16 |
| Active Directory and red team | 8 |
| Cryptography and passwords | 8 |
| SOC, DFIR and malware analysis | 17 |
| AI and LLM security | 18 |
| Challenge rooms | 42 |
| CVE rooms and events | 7 |

### Foundations: computers, Linux, Windows and security principles

| Room | Level | Notes |
|---|---|---|
| Linux Fundamentals Part 1 | Info | [notes](notes/01-foundations/linuxfundamentalspart1.md) |
| Linux Fundamentals Part 3 | Info | [notes](notes/01-foundations/linuxfundamentalspart3.md) |
| Windows Fundamentals 1 | Info | [notes](notes/01-foundations/windowsfundamentals1xbx.md) |
| Windows Fundamentals 2 | Info | [notes](notes/01-foundations/windowsfundamentals2x0x.md) |
| Learning Cyber Security | Easy | [notes](notes/01-foundations/beginnerpathintro.md) |
| Windows Fundamentals 3 | Info | [notes](notes/01-foundations/windowsfundamentals3xzx.md) |
| Principles of Security | Info | [notes](notes/01-foundations/principlesofsecurity.md) |
| Operating System Security | Easy | [notes](notes/01-foundations/operatingsystemsecurity.md) |
| Careers in Cyber | Info | [notes](notes/01-foundations/careersincyber.md) |
| Offensive Security Intro | Easy | [notes](notes/01-foundations/offensivesecurityintro.md) |
| Windows Command Line | Easy | [notes](notes/01-foundations/windowscommandline.md) |
| Search Skills | Easy | [notes](notes/01-foundations/searchskills.md) |
| Windows PowerShell | Easy | [notes](notes/01-foundations/windowspowershell.md) |
| Linux Shells | Easy | [notes](notes/01-foundations/linuxshells.md) |
| Starting Out In Cyber Sec | Easy | [notes](notes/01-foundations/startingoutincybersec.md) |
| Security Principles | Easy | [notes](notes/01-foundations/securityprinciples.md) |
| SQL Fundamentals | Easy | [notes](notes/01-foundations/sqlfundamentals.md) |
| Virtualisation Basics | Easy | [notes](notes/01-foundations/virtualisationbasics.md) |
| Operating Systems: Introduction | Easy | [notes](notes/01-foundations/operatingsystemsintroduction.md) |
| Linux CLI Basics | Easy | [notes](notes/01-foundations/linuxclibasics.md) |
| Windows Basics | Easy | [notes](notes/01-foundations/windowsbasics.md) |
| Cloud Computing Fundamentals | Easy | [notes](notes/01-foundations/cloudcomputingfundamentals.md) |
| Windows CLI Basics | Easy | [notes](notes/01-foundations/windowsclibasics.md) |
| Inside a Computer System | Easy | [notes](notes/01-foundations/insideacomputer.md) |
| Computer Types | Easy | [notes](notes/01-foundations/computertypes.md) |
| Data Representation | Easy | [notes](notes/01-foundations/datarepresentation.md) |
| Data Encoding | Easy | [notes](notes/01-foundations/dataencoding.md) |
| JavaScript: Simple Demo | Medium | [notes](notes/01-foundations/javascriptsimpledemo.md) |
| Python: Simple Demo | Easy | [notes](notes/01-foundations/pythonsimpledemo.md) |
| The CIA Triad | Easy | [notes](notes/01-foundations/theciatriad.md) |
| Database SQL Basics | Easy | [notes](notes/01-foundations/databasesqlbasics.md) |
| Become a Hacker | Easy | [notes](notes/01-foundations/becomeahacker.md) |
| Become a Defender | Easy | [notes](notes/01-foundations/becomeadefender.md) |
| Linux Fundamentals Part 2 | Info | [notes](notes/01-foundations/linuxfundamentalspart2vm.md) |

### Networking

| Room | Level | Notes |
|---|---|---|
| DNS in Detail | Easy | [notes](notes/02-networking/dnsindetail.md) |
| What is Networking? | Info | [notes](notes/02-networking/whatisnetworking.md) |
| Intro to LAN | Info | [notes](notes/02-networking/introtolan.md) |
| Packets & Frames | Info | [notes](notes/02-networking/packetsframes.md) |
| Extending Your Network | Info | [notes](notes/02-networking/extendingyournetwork.md) |
| Network Security | Easy | [notes](notes/02-networking/intronetworksecurity.md) |
| OSI Model | Info | [notes](notes/02-networking/osimodelzi.md) |
| Protocols and Servers | Easy | [notes](notes/02-networking/protocolsandservers.md) |
| Protocols and Servers 2 | Medium | [notes](notes/02-networking/protocolsandservers2.md) |
| Networking Concepts | Easy | [notes](notes/02-networking/networkingconcepts.md) |
| Networking Essentials | Easy | [notes](notes/02-networking/networkingessentials.md) |
| Networking Core Protocols | Easy | [notes](notes/02-networking/networkingcoreprotocols.md) |
| Networking Secure Protocols | Easy | [notes](notes/02-networking/networkingsecureprotocols.md) |
| Client-Server Basics | Easy | [notes](notes/02-networking/clientserverbasics.md) |

### Web application security

| Room | Level | Notes |
|---|---|---|
| OWASP Juice Shop | Easy | [notes](notes/03-web-security/owaspjuiceshop.md) |
| How Websites Work | Easy | [notes](notes/03-web-security/howwebsiteswork.md) |
| Putting it all together | Easy | [notes](notes/03-web-security/puttingitalltogether.md) |
| HTTP in Detail | Easy | [notes](notes/03-web-security/httpindetail.md) |
| Walking An Application | Easy | [notes](notes/03-web-security/walkinganapplication.md) |
| Authentication Bypass | Easy | [notes](notes/03-web-security/authenticationbypass.md) |
| IDOR | Easy | [notes](notes/03-web-security/idor.md) |
| Intro to SSRF | Easy | [notes](notes/03-web-security/ssrfqi.md) |
| Intro to Cross-site Scripting | Easy | [notes](notes/03-web-security/xss.md) |
| SQL Injection | Medium | [notes](notes/03-web-security/sqlinjectionlm.md) |
| Command Injection | Easy | [notes](notes/03-web-security/oscommandinjection.md) |
| File Inclusion | Medium | [notes](notes/03-web-security/fileinc.md) |
| Web Application Security | Easy | [notes](notes/03-web-security/introwebapplicationsecurity.md) |
| Burp Suite: The Basics | Info | [notes](notes/03-web-security/burpsuitebasics.md) |
| Burp Suite: Repeater | Info | [notes](notes/03-web-security/burpsuiterepeater.md) |
| Burp Suite: Intruder | Medium | [notes](notes/03-web-security/burpsuiteintruder.md) |
| Burp Suite: Other Modules | Easy | [notes](notes/03-web-security/burpsuiteom.md) |
| Burp Suite: Extensions | Easy | [notes](notes/03-web-security/burpsuiteextensions.md) |
| Upload Vulnerabilities | Easy | [notes](notes/03-web-security/uploadvulns.md) |
| SQLMAP | Easy | [notes](notes/03-web-security/sqlmap.md) |
| JWT Security | Easy | [notes](notes/03-web-security/jwtsecurity.md) |
| Advanced SQL Injection | Medium | [notes](notes/03-web-security/advancedsqlinjection.md) |
| Enumeration & Brute Force | Easy | [notes](notes/03-web-security/enumerationbruteforce.md) |
| Session Management | Easy | [notes](notes/03-web-security/sessionmanagement.md) |
| OAuth Vulnerabilities | Medium | [notes](notes/03-web-security/oauthvulnerabilities.md) |
| Multi-Factor Authentication | Easy | [notes](notes/03-web-security/multifactorauthentications.md) |
| JavaScript Essentials | Easy | [notes](notes/03-web-security/javascriptessentials.md) |
| Web Application Basics | Easy | [notes](notes/03-web-security/webapplicationbasics.md) |
| Introduction to Flask | Easy | [notes](notes/03-web-security/flask.md) |
| Race Conditions | Medium | [notes](notes/03-web-security/raceconditionsattacks.md) |
| SQLMap: The Basics | Easy | [notes](notes/03-web-security/sqlmapthebasics.md) |
| OWASP Top 10 2025: IAAA Failures | Easy | [notes](notes/03-web-security/owasptopten2025one.md) |
| OWASP Top 10 2025: Application Design Flaws | Easy | [notes](notes/03-web-security/owasptopten2025two.md) |
| OWASP Top 10 2025: Insecure Data Handling | Easy | [notes](notes/03-web-security/owasptopten2025three.md) |
| OWASP API Security Top 10 - 1 | Medium | [notes](notes/03-web-security/owaspapisecuritytop105w.md) |
| API Pentesting | Easy | [notes](notes/03-web-security/apitesting.md) |
| CSRF Introduction | Easy | [notes](notes/03-web-security/csrfintroduction.md) |
| Web Server Attacks - I | Medium | [notes](notes/03-web-security/webserverattacks.md) |
| Web Server Attacks - II | Medium | [notes](notes/03-web-security/webserverattacks2.md) |
| Modern Web Stacks | Easy | [notes](notes/03-web-security/modernwebstacks.md) |

### Reconnaissance, scanning and vulnerability assessment

| Room | Level | Notes |
|---|---|---|
| Nmap | Easy | [notes](notes/04-recon-scanning/furthernmap.md) |
| Nessus | Easy | [notes](notes/04-recon-scanning/rpnessusredux.md) |
| Content Discovery | Easy | [notes](notes/04-recon-scanning/contentdiscovery.md) |
| Subdomain Enumeration | Easy | [notes](notes/04-recon-scanning/subdomainenumeration.md) |
| Passive Reconnaissance | Easy | [notes](notes/04-recon-scanning/passiverecon.md) |
| Active Reconnaissance | Easy | [notes](notes/04-recon-scanning/activerecon.md) |
| Nmap Live Host Discovery | Medium | [notes](notes/04-recon-scanning/nmap01.md) |
| Nmap Basic Port Scans | Easy | [notes](notes/04-recon-scanning/nmap02.md) |
| Nmap Advanced Port Scans | Medium | [notes](notes/04-recon-scanning/nmap03.md) |
| Vulnerabilities 101 | Easy | [notes](notes/04-recon-scanning/vulnerabilities101.md) |
| Nmap Post Port Scans | Medium | [notes](notes/04-recon-scanning/nmap04.md) |
| Nmap: The Basics | Easy | [notes](notes/04-recon-scanning/nmap.md) |
| Vulnerability Scanner Overview | Easy | [notes](notes/04-recon-scanning/vulnerabilityscanneroverview.md) |
| Gobuster: The Basics | Easy | [notes](notes/04-recon-scanning/gobusterthebasics.md) |
| Understanding Vulnerability Databases | Easy | [notes](notes/04-recon-scanning/understandingvulnerabilitydatabases.md) |
| Basic Vulnerability Identification Techniques | Easy | [notes](notes/04-recon-scanning/basicvulnerabilityidentificationtechniques.md) |
| Vulnerability Scanning Tools | Medium | [notes](notes/04-recon-scanning/vulnerabilityscanningtools.md) |

### Penetration testing methodology, exploitation and privilege escalation

| Room | Level | Notes |
|---|---|---|
| Vulnversity | Easy | [notes](notes/05-pentest-methodology/vulnversity.md) |
| Pentesting Fundamentals | Easy | [notes](notes/05-pentest-methodology/pentestingfundamentals.md) |
| Blue | Easy | [notes](notes/05-pentest-methodology/blue.md) |
| What the Shell? | Easy | [notes](notes/05-pentest-methodology/introtoshells.md) |
| Linux Privilege Escalation | Medium | [notes](notes/05-pentest-methodology/linprivesc.md) |
| Metasploit: Exploitation | Easy | [notes](notes/05-pentest-methodology/metasploitexploitation.md) |
| Metasploit: Introduction | Easy | [notes](notes/05-pentest-methodology/metasploitintro.md) |
| Metasploit: Meterpreter | Easy | [notes](notes/05-pentest-methodology/meterpreter.md) |
| Exploit Vulnerabilities | Easy | [notes](notes/05-pentest-methodology/exploitingavulnerabilityv2.md) |
| Windows Privilege Escalation | Medium | [notes](notes/05-pentest-methodology/windowsprivesc20.md) |
| Shells Overview | Easy | [notes](notes/05-pentest-methodology/shellsoverview.md) |
| Writing Pentest Reports | Easy | [notes](notes/05-pentest-methodology/writingpentestreports.md) |
| Dive Into Pentesting | Easy | [notes](notes/05-pentest-methodology/diveintopentesting.md) |
| Penetration Testing Frameworks | Easy | [notes](notes/05-pentest-methodology/penetrationtestingframeworks.md) |
| Guided Pentest: Infrastructure | Easy | [notes](notes/05-pentest-methodology/guidedpentestinfrastructure.md) |
| Guided Pentest: Web | Easy | [notes](notes/05-pentest-methodology/guidedpentestweb.md) |

### Active Directory and red team operations

| Room | Level | Notes |
|---|---|---|
| Red Team Fundamentals | Easy | [notes](notes/06-active-directory-red-team/redteamfundamentals.md) |
| Active Directory Basics | Easy | [notes](notes/06-active-directory-red-team/winadbasics.md) |
| Lateral Movement and Pivoting | Easy | [notes](notes/06-active-directory-red-team/lateralmovementandpivoting.md) |
| Credentials Harvesting | Medium | [notes](notes/06-active-directory-red-team/credharvesting.md) |
| Phishing Basics | Easy | [notes](notes/06-active-directory-red-team/phishingbasics.md) |
| AD: Authenticated Enumeration | Medium | [notes](notes/06-active-directory-red-team/adauthenticatedenumeration.md) |
| AD: Basic Enumeration | Easy | [notes](notes/06-active-directory-red-team/adbasicenumeration.md) |
| AD: BadSuccessor | Medium | [notes](notes/06-active-directory-red-team/adbadsuccessor.md) |

### Cryptography, hashing and passwords

| Room | Level | Notes |
|---|---|---|
| Hydra | Easy | [notes](notes/07-passwords-crypto/hydra.md) |
| John the Ripper: The Basics | Easy | [notes](notes/07-passwords-crypto/johntheripperbasics.md) |
| Public Key Cryptography Basics | Easy | [notes](notes/07-passwords-crypto/publickeycrypto.md) |
| Cryptography Basics | Easy | [notes](notes/07-passwords-crypto/cryptographybasics.md) |
| Hashing Basics | Easy | [notes](notes/07-passwords-crypto/hashingbasics.md) |
| Introduction to Wordlists | Easy | [notes](notes/07-passwords-crypto/introductiontowordlists.md) |
| Cryptography Concepts | Easy | [notes](notes/07-passwords-crypto/cryptographyconcepts.md) |
| Password Cracking | Easy | [notes](notes/07-passwords-crypto/passwordcracking.md) |

### Defensive security: SOC, logs, IDS, forensics and malware analysis

| Room | Level | Notes |
|---|---|---|
| Intro to Digital Forensics | Easy | [notes](notes/08-defensive-soc-dfir/introdigitalforensics.md) |
| Defensive Security Intro | Easy | [notes](notes/08-defensive-soc-dfir/defensivesecurityintro.md) |
| Security Operations | Easy | [notes](notes/08-defensive-soc-dfir/securityoperations.md) |
| Wireshark: The Basics | Easy | [notes](notes/08-defensive-soc-dfir/wiresharkthebasics.md) |
| Tcpdump: The Basics | Easy | [notes](notes/08-defensive-soc-dfir/tcpdump.md) |
| Introduction to SIEM | Easy | [notes](notes/08-defensive-soc-dfir/introtosiem.md) |
| Incident Response Fundamentals | Easy | [notes](notes/08-defensive-soc-dfir/incidentresponsefundamentals.md) |
| Logs Fundamentals | Easy | [notes](notes/08-defensive-soc-dfir/logsfundamentals.md) |
| SOC Fundamentals | Easy | [notes](notes/08-defensive-soc-dfir/socfundamentals.md) |
| Digital Forensics Fundamentals | Easy | [notes](notes/08-defensive-soc-dfir/digitalforensicsfundamentals.md) |
| Firewall Fundamentals | Easy | [notes](notes/08-defensive-soc-dfir/firewallfundamentals.md) |
| IDS Fundamentals | Easy | [notes](notes/08-defensive-soc-dfir/idsfundamentals.md) |
| CyberChef: The Basics | Easy | [notes](notes/08-defensive-soc-dfir/cyberchefbasics.md) |
| CAPA: The Basics | Easy | [notes](notes/08-defensive-soc-dfir/capabasics.md) |
| FlareVM: Arsenal of Tools | Easy | [notes](notes/08-defensive-soc-dfir/flarevmarsenaloftools.md) |
| REMnux: Getting Started | Easy | [notes](notes/08-defensive-soc-dfir/remnuxgettingstarted.md) |
| Cyber Kill Chain | Medium | [notes](notes/08-defensive-soc-dfir/cyberkillchain.md) |

### AI and LLM security

| Room | Level | Notes |
|---|---|---|
| The Building Blocks of AI | Easy | [notes](notes/09-ai-security/aimlsecuritythreats.md) |
| AI Forensics | Medium | [notes](notes/09-ai-security/aiforensics.md) |
| Prompt Engineering | Easy | [notes](notes/09-ai-security/promptengineeringaisec.md) |
| AI Models & Data | Medium | [notes](notes/09-ai-security/aimodelsdata.md) |
| LLM Security | Medium | [notes](notes/09-ai-security/llmsecurity.md) |
| Data Poisoning in RAG Systems | Medium | [notes](notes/09-ai-security/datapoisoninginragsystems.md) |
| Securing the AI Supply Chain | Medium | [notes](notes/09-ai-security/securing-the-ai-supplychain.md) |
| Prompt Injection | Medium | [notes](notes/09-ai-security/promptinjectionls.md) |
| RAG Security Fundamentals | Easy | [notes](notes/09-ai-security/ragsecurityfundamentals.md) |
| Jailbreaking | Medium | [notes](notes/09-ai-security/jailbreaking.md) |
| Understanding AI Supply Chains | Easy | [notes](notes/09-ai-security/understanding-ai-supplychains.md) |
| Sensitive Information Disclosure | Medium | [notes](notes/09-ai-security/sensitiveinformationdisclosure.md) |
| AI Threat Modelling | Medium | [notes](notes/09-ai-security/aithreatmodelling.md) |
| Securing AI Systems | Medium | [notes](notes/09-ai-security/securingaisystems.md) |
| AI System Reconnaissance | Medium | [notes](notes/09-ai-security/aisystemreconnaissance.md) |
| Prompt Defence | Medium | [notes](notes/09-ai-security/promptdefence.md) |
| Supply Chain Attack Vectors | Medium | [notes](notes/09-ai-security/supplychain-attack-vectors.md) |
| AI Security Threats | Easy | [notes](notes/09-ai-security/aisecuritythreats.md) |

### Challenge rooms (spoiler-free skill notes)

| Room | Level | Notes |
|---|---|---|
| Mr Robot CTF | Medium | [notes](notes/10-challenges/mrrobot.md) |
| Basic Pentesting | Easy | [notes](notes/10-challenges/basicpentestingjt.md) |
| Pickle Rick | Easy | [notes](notes/10-challenges/picklerick.md) |
| Vulnerability Capstone | Easy | [notes](notes/10-challenges/vulnerabilitycapstone.md) |
| Net Sec Challenge | Easy | [notes](notes/10-challenges/netsecchallenge.md) |
| Compiled | Easy | [notes](notes/10-challenges/compiled.md) |
| Hammer | Medium | [notes](notes/10-challenges/hammer.md) |
| Missing Person | Easy | [notes](notes/10-challenges/missingperson.md) |
| Water Bottle | Easy | [notes](notes/10-challenges/waterbottle.md) |
| Corridor | Easy | [notes](notes/10-challenges/corridor.md) |
| Agent T | Easy | [notes](notes/10-challenges/agentt.md) |
| Neighbour | Easy | [notes](notes/10-challenges/neighbour.md) |
| Dig Dug | Easy | [notes](notes/10-challenges/digdug.md) |
| Lo-Fi | Easy | [notes](notes/10-challenges/lofi.md) |
| CyberHeroes | Easy | [notes](notes/10-challenges/cyberheroes.md) |
| Confidential | Easy | [notes](notes/10-challenges/confidential.md) |
| Intermediate Nmap | Easy | [notes](notes/10-challenges/intermediatenmap.md) |
| MD2PDF | Easy | [notes](notes/10-challenges/md2pdf.md) |
| TakeOver | Easy | [notes](notes/10-challenges/takeover.md) |
| W1seGuy | Easy | [notes](notes/10-challenges/w1seguy.md) |
| The Game | Easy | [notes](notes/10-challenges/hfb1thegame.md) |
| Order | Easy | [notes](notes/10-challenges/hfb1order.md) |
| Oracle 9 | Easy | [notes](notes/10-challenges/oracle9.md) |
| Hide and Seek | Easy | [notes](notes/10-challenges/hfb1hideandseek.md) |
| The Phishing Pond | Easy | [notes](notes/10-challenges/phishingpond.md) |
| Lookback | Easy | [notes](notes/10-challenges/lookback.md) |
| ContAInment | Medium | [notes](notes/10-challenges/containment.md) |
| Recruit | Medium | [notes](notes/10-challenges/recruitwebchallenge.md) |
| Support | Medium | [notes](notes/10-challenges/support.md) |
| Evil-GPT v2 | Easy | [notes](notes/10-challenges/hfb1evilgptv2.md) |
| Digital Footprint | Easy | [notes](notes/10-challenges/osintchallengeiv.md) |
| BankGPT | Easy | [notes](notes/10-challenges/bankgpt.md) |
| HealthGPT | Easy | [notes](notes/10-challenges/healthgpt.md) |
| White Rabbit | Medium | [notes](notes/10-challenges/whiterabbit.md) |
| Checkpoint | Easy | [notes](notes/10-challenges/checkpoint.md) |
| Checkmate | Easy | [notes](notes/10-challenges/checkmate.md) |
| UnIndexed | Medium | [notes](notes/10-challenges/unindexedchallenge.md) |
| Lockdown | Medium | [notes](notes/10-challenges/lockdownai.md) |
| LLMborghini | Easy | [notes](notes/10-challenges/llmborghini.md) |
| AI Threat Modelling Assessment | Easy | [notes](notes/10-challenges/aithreatmodellingassessment.md) |
| The Concierge Knows Too Much | Easy | [notes](notes/10-challenges/hh-theconciergeknows-2d7eb4d9.md) |
| Room 404 | Easy | [notes](notes/10-challenges/hh-room404-804573bf.md) |

### CVE rooms and events

| Room | Level | Notes |
|---|---|---|
| Moniker Link (CVE-2024-21413) | Easy | [notes](notes/11-cves-and-events/monikerlink.md) |
| Advent of Cyber 2024 | Easy | [notes](notes/11-cves-and-events/adventofcyber2024.md) |
| Tomcat: CVE-2024-50379 | Easy | [notes](notes/11-cves-and-events/tomcatcve202450379.md) |
| n8n: CVE-2025-68613 | Easy | [notes](notes/11-cves-and-events/n8ncve202568613.md) |
| CVE-2026-46300: Fragnesia | Easy | [notes](notes/11-cves-and-events/cve202646300.md) |
| CVE-2026-42945: Nginx Rift | Easy | [notes](notes/11-cves-and-events/cve202642945.md) |
| NoScope: Finding RCE | Medium | [notes](notes/11-cves-and-events/noscoperce.md) |

---

*Maintained by Felipe Melo (OwlRC). Room content belongs to TryHackMe; these notes are my own summaries for learning.*
