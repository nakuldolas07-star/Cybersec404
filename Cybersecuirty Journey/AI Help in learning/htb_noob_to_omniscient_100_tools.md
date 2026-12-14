# HTB Journey: 100 Tools, Noob → Omniscient

A curated, difficulty-ordered list of tools/software used across the Hack The Box (and general pentesting/CTF) ecosystem. Each entry: **why** it matters, **how** it's generally used, **when** you'll reach for it. Source ecosystems: GitHub, Reddit (r/hackthebox, r/netsec), official docs, Kali/ParrotOS repos.

> Install base: Kali Linux or ParrotOS (both ship most of tier 1–2 pre-installed).

---

## TIER 1 — Absolute Basics (Week 1–2)

1. **Nmap** — Why: the universal port/service scanner, first command on every box. How: `nmap -sC -sV -p- <ip>`. When: start of every single engagement.
2. **Netcat (nc)** — Why: "the TCP/IP swiss army knife," used for banner grabbing, reverse shells, file transfer. How: `nc -lvnp 4444`. When: constantly, especially shell catching.
3. **Wireshark** — Why: visualize packet captures, understand protocols. How: open .pcap, filter traffic. When: learning networking basics / forensics challenges.
4. **ping / traceroute** — Why: basic host reachability check. How: built-in OS commands. When: before anything else.
5. **SSH client (OpenSSH)** — Why: remote shell access to boxes & your own VPS. How: `ssh user@ip`. When: every connect.
6. **VirtualBox / VMware** — Why: run Kali/ParrotOS safely. How: import OVA. When: setup day one.
7. **Kali Linux (or ParrotOS)** — Why: pre-loaded pentest distro. How: boot as VM. When: your main attack machine.
8. **OpenVPN** — Why: connects you into HTB's labs. How: `openvpn yourfile.ovpn`. When: every HTB session.
9. **curl / wget** — Why: fetch web content/files from CLI. How: `curl http://ip/page`. When: enumerating web, downloading exploits.
10. **Text editor (nano/vim/VS Code)** — Why: edit scripts and configs. How: `vim file`. When: always.

---

## TIER 2 — Web Enumeration & Recon (Week 2–4)

11. **Gobuster** — Why: directory/file/subdomain brute-forcing, fast (Go-based). How: `gobuster dir -u http://ip -w wordlist.txt`. When: every web box.
12. **Dirbuster/Dirb** — Why: older alternative to gobuster, still common in writeups. How: GUI or CLI wordlist brute force. When: web enum, legacy tutorials reference it a lot.
13. **ffuf** — Why: fast web fuzzer, flexible (params, headers, vhosts). How: `ffuf -u http://ip/FUZZ -w list.txt`. When: once comfortable past gobuster, for parameter/vhost fuzzing.
14. **Nikto** — Why: automated web server vuln scanner (old CVEs, misconfigs). How: `nikto -h http://ip`. When: quick web triage.
15. **Burp Suite (Community)** — Why: THE web proxy for intercepting/modifying HTTP requests. How: set browser proxy to 127.0.0.1:8080, intercept. When: any manual web app testing — non-negotiable skill.
16. **OWASP ZAP** — Why: free Burp alternative, good automated scanner. How: GUI, point at target. When: if you prefer free/automation-heavy workflow.
17. **WhatWeb** — Why: fingerprints CMS/framework/tech stack. How: `whatweb http://ip`. When: start of web recon.
18. **Wappalyzer (browser ext)** — Why: same idea, visual, in-browser. How: install extension. When: quick glance while browsing target.
19. **SearchSploit** — Why: offline Exploit-DB search. How: `searchsploit apache 2.4.49`. When: after version fingerprinting.
20. **CyberChef** — Why: "the cyber swiss army knife" for encoding/decoding/crypto. How: web GUI, drag recipes. When: whenever you see base64/hex/weird encoded strings.

---

## TIER 3 — Subdomain / DNS / OSINT (Week 3–5)

21. **Sublist3r** — Why: subdomain enumeration via OSINT sources. How: `sublist3r -d domain.com`. When: wide-scope web assessments.
22. **Amass** — Why: deeper, more thorough subdomain/attack-surface mapping (OWASP project). How: `amass enum -d domain.com`. When: real-world recon, bug bounty style.
23. **dnsenum / dnsrecon** — Why: DNS zone info, records, brute force. How: `dnsrecon -d domain.com`. When: AD/DNS-heavy boxes.
24. **theHarvester** — Why: gathers emails/names/subdomains from public sources. How: `theHarvester -d domain.com -b all`. When: OSINT-flavored boxes.
25. **Shodan** — Why: search engine for exposed devices/services. How: web/API, `shodan search <query>`. When: external recon, real-world style.
26. **crt.sh (web)** — Why: certificate transparency logs reveal subdomains. How: browse crt.sh/?q=domain. When: passive subdomain discovery.
27. **Google Dorking** — Why: find exposed files/pages via search operators. How: `site:domain.com filetype:pdf`. When: OSINT phase.
28. **Recon-ng** — Why: modular OSINT framework, automates recon workflows. How: `recon-ng` interactive shell. When: once you outgrow manual OSINT.
29. **Maltego** — Why: visual link-analysis for OSINT relationships. How: GUI, run "transforms." When: advanced OSINT/people-tracing challenges.
30. **WPScan** — Why: WordPress-specific vuln scanner (plugins/themes/users). How: `wpscan --url http://ip`. When: any WordPress target.

---

## TIER 4 — Exploitation Fundamentals (Week 4–8)

31. **Metasploit Framework (msfconsole)** — Why: the industry-standard exploitation framework, huge module library. How: `msfconsole`, `search`, `use`, `set RHOSTS`, `run`. When: once you understand manual exploitation — don't rely on it too early, HTB purists frown on msf-only solves but it's essential to learn.
32. **msfvenom** — Why: generates payloads/shellcode for reverse shells. How: `msfvenom -p windows/meterpreter/reverse_tcp LHOST=x LPORT=y -f exe > shell.exe`. When: pairing with manual exploits.
33. **Reverse Shell Cheat Sheet (PayloadsAllTheThings / pentestmonkey repo)** — Why: copy-paste one-liners for every language (bash, python, php, nc). How: GitHub repo reference. When: anytime you get command execution and need a shell.
34. **Python (pwntools lib later, but base python first)** — Why: scripting glue for almost every exploit. How: write custom scripts to automate exploitation. When: constantly, it's the pentester's main language.
35. **Burp Suite Repeater/Intruder** — Why: manual request tampering & basic fuzzing within Burp. How: send request to Repeater, edit, resend. When: testing auth bypass, injection points.
36. **SQLmap** — Why: automates SQL injection discovery & exploitation. How: `sqlmap -u "http://ip/page?id=1" --dbs`. When: after manually confirming injection point.
37. **Hydra** — Why: fast network login brute-forcer (ssh, ftp, http-forms, etc). How: `hydra -l user -P rockyou.txt ssh://ip`. When: weak credential boxes.
38. **Medusa** — Why: alternative brute-forcer, sometimes faster for specific protocols. How: similar syntax to hydra. When: hydra fails/times out on a protocol.
39. **CrackMapExec (CME) / NetExec (its successor)** — Why: Swiss-army tool for SMB/AD enumeration & credential spraying. How: `netexec smb <ip> -u user -p pass`. When: Windows/AD environments — used constantly past OSCP-level.
40. **Rockyou.txt (wordlist)** — Why: THE default password wordlist shipped in Kali. How: `/usr/share/wordlists/rockyou.txt`. When: any brute force/cracking task.

---

## TIER 5 — Password Cracking & Hashes (Week 5–8)

41. **John the Ripper (JtR)** — Why: offline password/hash cracker, huge format support. How: `john hash.txt --wordlist=rockyou.txt`. When: cracking captured hashes.
42. **Hashcat** — Why: GPU-accelerated cracker, much faster than John for large jobs. How: `hashcat -m 0 hash.txt rockyou.txt`. When: when John is too slow / you have a GPU.
43. **CrackStation / online hash lookups** — Why: quick lookup for common hashes without local compute. How: paste hash on website. When: quick triage before full cracking session.
44. **hash-identifier / hashid** — Why: identifies hash type from format. How: `hashid <hash>`. When: before choosing cracking mode.
45. **zip2john / rar2john / ssh2john / office2john** — Why: convert protected files into crackable hash format. How: `zip2john file.zip > hash.txt`. When: password-protected archives/keys on a box.

---

## TIER 6 — Privilege Escalation (Week 6–10)

46. **LinPEAS** — Why: automated Linux privesc enumeration script, flags misconfigs in color. How: upload & run `./linpeas.sh`. When: every Linux box, post-shell.
47. **WinPEAS** — Why: Windows equivalent of LinPEAS. How: run `winPEASx64.exe` on target. When: every Windows box, post-shell.
48. **LES (Linux Exploit Suggester)** — Why: suggests kernel exploits based on version. How: `./les.sh`. When: kernel-based privesc hunting.
49. **pspy** — Why: monitor Linux processes without root, spot cron jobs/scheduled tasks. How: `./pspy64`. When: suspect cron-based privesc.
50. **GTFOBins (site/repo)** — Why: catalog of Unix binaries that can be abused for privesc (sudo/suid). How: lookup binary name on gtfobins.github.io. When: whenever `sudo -l` or SUID bits reveal exploitable binaries.
51. **LOLBAS (site/repo)** — Why: Windows equivalent of GTFOBins — "living off the land" binaries. How: lookup binary at lolbas-project.github.io. When: Windows privesc/evasion.
52. **Linux Smart Enumeration (LSE)** — Why: alternative to linpeas, more configurable verbosity. How: `./lse.sh -l1`. When: when you want less noisy output than linpeas.
53. **PowerUp.ps1** — Why: PowerShell script for Windows privesc enumeration. How: `Import-Module .\PowerUp.ps1; Invoke-AllChecks`. When: classic Windows privesc path.
54. **Seatbelt** — Why: deeper C# host enumeration (situational awareness) for Windows. How: run compiled binary on target. When: advanced Windows privesc/AD recon.
55. **JAWS (Just Another Windows (enum) Script)** — Why: PowerShell enum alternative to WinPEAS. How: run `.ps1` script. When: variety/backup enum tool.

---

## TIER 7 — Active Directory (Week 8–14) — HTB's bread & butter

56. **BloodHound** — Why: maps AD attack paths visually (who can own Domain Admin). How: ingest data via SharpHound, analyze graph in Neo4j GUI. When: once you land in any AD environment — essential skill.
57. **SharpHound** — Why: the data collector that feeds BloodHound. How: run `.exe`/`.ps1` on domain-joined host. When: paired with BloodHound always.
58. **Impacket suite** (secretsdump, psexec, wmiexec, GetUserSPNs, etc.) — Why: Python library/tools for AD protocol abuse (SMB/Kerberos/WMI). How: `python3 secretsdump.py domain/user:pass@ip`. When: constantly in AD boxes — arguably most-used toolkit after nmap.
59. **Rubeus** — Why: C# Kerberos abuse toolkit (kerberoasting, ticket manipulation). How: run on Windows host, `.exe kerberoast`. When: Kerberoasting/AS-REP roasting attacks.
60. **Mimikatz** — Why: extracts plaintext creds/hashes/tickets from Windows memory (LSASS). How: `mimikatz.exe`, `sekurlsa::logonpasswords`. When: post-exploitation credential harvesting on Windows.
61. **Kerbrute** — Why: fast Kerberos username enumeration & password spraying. How: `kerbrute userenum -d domain users.txt`. When: initial AD foothold / valid username discovery.
62. **Responder** — Why: poisons LLMNR/NBT-NS to capture NTLM hashes on the network. How: `responder -I eth0`. When: internal network with broadcast name resolution misconfig.
63. **ntlmrelayx (Impacket)** — Why: relays captured NTLM auth to another host for access. How: pairs with Responder output. When: after capturing hashes, escalate via relay.
64. **Evil-WinRM** — Why: the go-to WinRM shell client for Windows post-exploitation. How: `evil-winrm -i ip -u user -p pass`. When: whenever WinRM (port 5985) is open with creds.
65. **CrackMapExec / NetExec (again, deeper use)** — Why: password spraying, hash passing across whole subnets. How: `netexec smb subnet/24 -u user -H hash`. When: lateral movement across AD.
66. **PowerView** — Why: PowerShell AD recon script, manual BloodHound alternative. How: `Import-Module PowerView.ps1`. When: when GUI tools aren't available, manual enum.
67. **ldapsearch / windapsearch** — Why: raw LDAP queries against AD. How: `ldapsearch -x -H ldap://ip -b "dc=domain,dc=com"`. When: deep manual AD enumeration.
68. **CertiPy / Certify** — Why: abuse AD Certificate Services (ADCS) misconfigs for privesc. How: `certipy find -u user -p pass -dc-ip ip`. When: advanced AD boxes featuring ADCS escalation paths.

---

## TIER 8 — Web Exploitation (Advanced) (Week 10–16)

69. **Burp Suite Pro (if budget allows)** — Why: full Intruder speed, extensions (not just Community). How: paid license. When: once you're serious/doing bug bounty too.
70. **XSStrike / Dalfox** — Why: automated XSS detection & payload generation. How: `dalfox url http://ip?q=FUZZ`. When: XSS-heavy challenges.
71. **Commix** — Why: automates command injection discovery/exploitation. How: `commix --url="http://ip/page?x=1"`. When: suspected OS command injection.
72. **Tplmap** — Why: automated Server-Side Template Injection (SSTI) exploitation. How: `python tplmap.py -u 'http://ip/page?name=x'`. When: SSTI-flagged apps (Jinja2, Twig, etc).
73. **JWT_Tool** — Why: analyze/forge/attack JSON Web Tokens. How: `python3 jwt_tool.py <token>`. When: apps using JWT auth.
74. **Arjun** — Why: discovers hidden HTTP parameters. How: `arjun -u http://ip/page`. When: param-based vuln hunting (IDOR, injection).
75. **Feroxbuster** — Why: Rust-based recursive content discovery, faster/smarter than gobuster for deep dirs. How: `feroxbuster -u http://ip`. When: large web apps needing recursive brute force.
76. **GraphQL Voyager / InQL (Burp ext)** — Why: explore & attack GraphQL APIs. How: point at `/graphql` endpoint. When: GraphQL-based boxes (growing trend).
77. **Postman / Insomnia** — Why: craft & test API requests manually. How: GUI, build request collections. When: API-heavy/REST challenges.
78. **PHP/Python deserialization tools (ysoserial, phpggc)** — Why: generate deserialization exploit payloads. How: `ysoserial -p CommonsCollections1 -c "cmd"`. When: insecure deserialization vulns (Java/PHP).

---

## TIER 9 — Binary Exploitation / Reverse Engineering (Week 12–20, parallel track)

79. **GDB + GEF/pwndbg plugin** — Why: debugger for binary analysis, GEF/pwndbg add exploit-dev helper commands. How: `gdb ./binary`, then `gef` commands. When: pwn challenges, buffer overflows.
80. **Ghidra** — Why: free NSA-built disassembler/decompiler, reads binaries like pseudo-C. How: GUI, import binary, analyze. When: reverse engineering challenges.
81. **IDA Free/Pro** — Why: industry-standard disassembler (alternative to Ghidra). How: GUI, load binary. When: RE, especially malware analysis style challenges.
82. **pwntools (Python lib)** — Why: framework for writing exploit scripts (buffer overflows, ROP). How: `from pwn import *` in script. When: binary exploitation once comfortable with GDB basics.
83. **checksec** — Why: checks binary protections (NX, ASLR, canaries, PIE). How: `checksec --file=binary`. When: first step before any pwn attempt.
84. **ROPgadget / ropper** — Why: finds ROP gadgets for chaining exploits when protections block shellcode. How: `ROPgadget --binary=./bin`. When: advanced buffer overflow with NX enabled.
85. **radare2 / Cutter (GUI for r2)** — Why: another free disassembler/debugger framework, scriptable. How: `r2 ./binary`. When: alternative to Ghidra/IDA depending on preference.
86. **strings / file / objdump / readelf** — Why: basic binary triage utilities (built into Linux). How: `strings binary | less`. When: first look at any unknown binary.
87. **Angr** — Why: symbolic execution framework for automated binary analysis. How: Python scripting with angr library. When: advanced CTF pwn/RE when manual analysis stalls.

---

## TIER 10 — Pivoting, Tunneling & Post-Exploitation (Week 14–20)

88. **Chisel** — Why: fast TCP tunneling tool over HTTP, great for pivoting into internal networks. How: `chisel server -p 8000 --reverse` / `chisel client ip:8000 R:socks`. When: multi-homed boxes, internal pivoting.
89. **Ligolo-ng** — Why: modern, easy tunneling tool (newer favorite over chisel in many writeups). How: set up proxy + agent, route traffic. When: pivoting into segmented networks.
90. **SSH tunneling (-L/-R/-D flags)** — Why: native, no extra tools needed for port forwarding. How: `ssh -L 8080:internal-ip:80 user@pivot`. When: whenever you have SSH access and need to reach internal hosts.
91. **Proxychains** — Why: routes any tool's traffic through a SOCKS proxy (for pivoted networks). How: `proxychains nmap -sT internal-ip`. When: running recon tools through a pivot.
92. **Socat** — Why: advanced relay tool, more flexible than netcat for port forwarding. How: `socat TCP-LISTEN:4444,fork TCP:internal-ip:80`. When: complex relay/pivot scenarios.
93. **Metasploit's autoroute/portfwd modules** — Why: built-in pivoting once you have a Meterpreter session. How: `run autoroute -s subnet`. When: if already using Metasploit on a pivot box.

---

## TIER 11 — Automation, Note-Taking & Workflow (ongoing, but learn by week 4)

94. **CherryTree / Obsidian** — Why: structured note-taking for documenting findings (required habit for OSCP-style exams too). How: tree-based notes per box. When: from day one — document everything.
95. **tmux** — Why: terminal multiplexer, keep multiple panes/sessions organized, survive SSH drops. How: `tmux new -s session`. When: as soon as you juggle multiple shells/scans.
96. **AutoRecon** — Why: automates the initial nmap + service-specific enum scans. How: `autorecon <ip>`. When: once you understand manual recon, to speed up repetitive early steps.
97. **Nmap Automator** — Why: similar auto-recon wrapper script (community/GitHub favorite). How: `./nmapAutomator.sh -H ip -t All`. When: alternative to AutoRecon, personal preference.
98. **PayloadsAllTheThings (repo, not a tool but essential reference)** — Why: the single best GitHub repo of attack payloads/cheatsheets across every vuln class. How: clone repo, search by vuln type. When: literally every single box, as a reference.
99. **HackTricks (site, same category)** — Why: the other essential reference wiki, broader methodology + AD + cloud. How: browse book.hacktricks.xyz. When: alongside PayloadsAllTheThings, constant reference.
100. **Hack The Box / TryHackMe forums + r/hackthebox (community)** — Why: official/community discussion for stuck points (no spoilers policy respected). How: search before posting, use official Discord. When: when truly stuck after exhausting the above.

---

## Suggested Progression Order (condensed)

1. Networking + Linux basics → Tier 1
2. Web recon/enum → Tier 2–3
3. Manual + semi-automated exploitation → Tier 4–5
4. Linux/Windows privesc → Tier 6
5. Active Directory (this is where most of HTB's mid/hard boxes live) → Tier 7
6. Advanced web → Tier 8
7. Binary exploitation/RE (can run in parallel once comfortable with Tier 1–6) → Tier 9
8. Pivoting/tunneling for multi-box networks (Pro Labs) → Tier 10
9. Workflow tools used throughout → Tier 11

**Note on completeness:** this is a representative, learning-oriented 100 — not literally every tool in existence (that would be thousands and unlearnable). These are the ones that appear repeatedly across official HTB writeups, top Reddit threads, OSCP prep guides, and major GitHub pentest-tool-list repos (e.g. `Hack-with-Github/Awesome-Hacking`, `enaqx/awesome-pentest`). If you master these ~100, you'll recognize essentially every tool mentioned in HTB writeups going forward.
