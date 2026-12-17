# Daftar Isi — Learning Notes

Dokumen ini merangkum **garis besar lengkap seluruh materi yang dipelajari** di dalam repositori `learning-notes`. Struktur bagian utama dijaga ringkas di tingkat folder utama (`01`, `02`, `03`, `04`, dst.), sementara isi materinya disusun dalam poin-poin daftar isi berdasarkan seluruh catatan hingga ke subfolder terdalam.

---

## Peta Ringkas Repositori

| Folder Utama | Bagian / Path | Catatan Terisi | Status |
| :--- | :--- | :---: | :--- |
| [**`tryhackme/`**](#1-tryhackme) | [`01-pre-security`](./tryhackme/01-pre-security/) | 28 `.md` *(+2 `[GAADA]`)* | Hampir lengkap |
| | [`02-cyber-security-101`](./tryhackme/02-cyber-security-101/) | 54 `.md` *(+4 `[GAADA]`)* | Hampir lengkap |
| | [`03-junior-pentester`](./tryhackme/03-junior-pentester/) | 14 `.md` *(+1 kosong, 1 duplikat)* | Sedang berjalan |
| | [`04-soc-level-1`](./tryhackme/04-soc-level-1/) | 23 `.md` | Sedang berjalan |
| [**`coursera/`**](#2-coursera) | [`01-foundations-of-cybersecruity`](./coursera/01-foundations-of-cybersecruity/) | 0 `.md` *(4 folder kosong)* | Belum diisi |
| | [`02-play-it-safe-manage-security-risks`](./coursera/02-play-it-safe-manage-security-risks/) | 16 `.md` | Lengkap |
| | [`03-connect-and-protect-networks-and-network-security`](./coursera/03-connect-and-protect-networks-and-network-security/) | 18 `.md` | Lengkap |
| | [`04-tools-of-the-trade-linux-and-sql`](./coursera/04-tools-of-the-trade-linux-and-sql/) | 6 `.md` | Sedang berjalan |
| [**`network/`**](#3-network) | [`ip4.md`](./network/ip4.md) *(IPv4 & Subnetting)* | 1 `.md` | Bab 11.1–11.8 lengkap |
| [**`english/`**](#4-english) | [Fase 1 — Beginner (`01`–`10`)](./english/) | 10 `.md` | Fase 1 lengkap |
| [**`linux-labs/`**](#5-linux-labs) | — | 0 file | Masih kosong |

---

## 1. TryHackMe

Folder [`tryhackme/`](./tryhackme/) berisi catatan perjalanan belajar terstruktur dari fondasi teknis pemula hingga spesialisasi *offensive* (Junior Pentester) dan *defensive* (SOC Level 1).

---

### [`01-pre-security`](./tryhackme/01-pre-security/) — Fondasi Teknis Cybersecurity

> **Gambaran Besar:** Membangun pondasi teknis keamanan siber dari nol—mulai dari pengenalan *offensive/defensive security*, cara kerja jaringan dan web, perangkat keras/virtualisasi/cloud, sistem operasi (Linux & Windows), dasar perangkat lunak (representasi data, encoding, Python, JS, SQL), hingga CIA Triad, kriptografi, dan simulasi awal penyerang vs pembela.

#### Materi yang Dipelajari

- **Pengenalan Keamanan Siber**
  - Konsep *Offensive Security* (simulasi penyerang secara etis & berizin) vs *Defensive Security*
  - *Enumeration / Content Discovery* dan *Directory Brute Force*
  - *Broken Access Control* dan *Proof of Concept (PoC)*

- **Dasar Jaringan (Network Fundamentals)**
  - **Konsep & Identifikasi Perangkat**
    - Definisi jaringan, perbedaan Internet vs WWW (ARPANET & Tim Berners-Lee)
    - *Private Network* vs *Public Network*
    - IPv4 vs IPv6, serta IP Private vs IP Public
    - MAC Address dan *MAC Spoofing*
    - Diagnostik ICMP (`ping`)
  - **LAN, Topologi & Protokol Dasar**
    - Topologi LAN (*Star, Bus, Ring*)
    - Perangkat jaringan: Hub, Switch Layer 2, Router Layer 3, dan Layer 3 Switch
    - Subnetting dasar
    - **ARP** dan ancaman *ARP Spoofing / MitM*
    - **DHCP** dan proses **DORA**
  - **Model Jaringan, Paket & Port**
    - **OSI Model (7 Layer)** dan **TCP/IP Model (4 Layer)**
    - Perbedaan **Packet** vs **Frame**, serta *Encapsulation / Decapsulation*
    - Header IP
    - **TCP** (*Three-Way Handshake*, flags `SYN/ACK/FIN/RST`, 4-step teardown) vs **UDP**
    - Port umum: `21, 22, 80, 443, 445, 3389`
    - Pengenalan scan Nmap (`-sT` vs `-sS`)
  - **Perluasan & Keamanan Jaringan**
    - **Port Forwarding**
    - **Firewall**: *Stateful* vs *Stateless*
    - **VPN**: protokol PPP, PPTP, dan IPSec
    - **VLAN** dan perbedaannya dengan subnetting

- **Cara Kerja Web (How the Web Works)**
  - **DNS**
    - Hierarki domain: Root, gTLD/ccTLD, SLD, dan Subdomain
    - Jenis record: `A`, `AAAA`, `CNAME`, `MX`, dan `TXT`
    - Alur resolusi DNS 5 tahap dan caching TTL
  - **HTTP / HTTPS**
    - Anatomi URL dan struktur raw request/response
    - HTTP Methods CRUD (`GET, POST, PUT, DELETE`)
    - Status codes (`1xx–5xx`) dan request/response headers
    - *Cookies* untuk mengatasi sifat *stateless*
    - *Path Parameters* vs *Query Parameters*
  - **Anatomi, Kerentanan & Infrastruktur Web**
    - Front-End (HTML5, CSS, JS) vs Back-End (PHP, Python, NodeJS)
    - **Sensitive Data Exposure** (kebocoran di source code)
    - **HTML Injection** dan teknik *input sanitisation*
    - Infrastruktur web: **Load Balancer**, **CDN**, **Database**, **WAF**, **Web Server** (Apache, Nginx, IIS), dan **Virtual Hosts**

- **Dasar Komputer, Virtualisasi & Cloud (Computer Fundamentals)**
  - **Hardware & Booting**
    - Komponen utama: Motherboard, CPU, RAM (*volatile*) vs HDD/SSD (*non-volatile*), GPU, PSU, dan NIC
    - Relevansi keamanan: *memory forensics* dan ransomware
    - **5 tahap booting**: Power → UEFI/BIOS → POST → Boot Device → Bootloader (ancaman *bootkit / firmware rootkit*)
  - **Klasifikasi Komputer & Client-Server**
    - Desktop, Laptop, Workstation, Server 24/7 (redundansi), Smartphone
    - Perbedaan **IoT vs Embedded** berdasarkan konektivitas
    - Model **Client-Server**, 9 core HTTP methods RFC, dan inspeksi trafik di DevTools
  - **Virtualisasi**
    - Hypervisor **Type 1 (Bare-Metal)** vs **Type 2 (Hosted)**
    - **Virtual Machine (VM)** vs **Container (Docker)**
    - *Snapshot* dan monitoring resource host
  - **Cloud Computing**
    - Evolusi cloud dan optimasi biaya resource
    - Deployment model: *Public, Private, Hybrid Cloud*
    - Service model: **IaaS, PaaS, SaaS**
    - Konsep dasar AWS EC2 dan Region

- **Dasar Sistem Operasi (Operating System Basics)**
  - **Arsitektur & Jenis OS**
    - *Kernel Space* vs *User Space*, *System Call*, dan HAL/driver
    - 5 tugas inti OS: Process, Memory, File System, User, dan Device management
    - Kategori OS: Desktop, Server headless, Mobile, Embedded/RTOS, dan Cloud/Container
  - **Windows GUI & Keamanan Bawaan**
    - Tipe akun, File Explorer, Settings vs Control Panel, Task Manager (PID/Services)
    - Windows Update, Windows Security (scan EICAR), dan Windows Defender Firewall
  - **CLI Linux & Windows**
    - Navigasi filesystem, pencarian file, dan pengecekan info sistem/jaringan di Terminal Linux & CMD Windows
  - **OS Security**
    - 3 celah utama: password lemah (top 20 NCSC), weak file permissions & *least privilege*, serta Trojan & Ransomware
    - Alur serangan berantai menuju akses `root`

- **Dasar Perangkat Lunak & Data (Software Basics)**
  - **Representasi Data** — biner, desimal, heksadesimal, oktal, bit/byte, dan warna RGB (3-bit & 24-bit True Color hex)
  - **Data Encoding** — ASCII, Extended ASCII (`ISO-8859`, `Windows-1252`), **Unicode** (`U+XXXX`), dan perbandingan **UTF-8 / UTF-16 / UTF-32**
  - **Dasar Pemrograman** — variabel, kondisional, loop, dan validasi input Regex di **Python** dan **JavaScript (Node.js)**
  - **Dasar Database & SQL** — tabel relasional, integritas data, serta query `SELECT`, `FROM`, `WHERE`, dan `ORDER BY ASC/DESC`

- **Serangan & Pertahanan (Attacks and Defenses)**
  - **CIA Triad** — pola pikir analisis insiden (*Confidentiality, Integrity, Availability*)
  - **Kriptografi Dasar**
    - *Plaintext, Ciphertext, Key, Algorithm*
    - Enkripsi simetris (Caesar Cipher, AES, *Key Distribution Problem*) vs asimetris (Public/Private key)
    - **Hybrid Encryption** (HTTPS/VPN) dan **PKI** (Sertifikat Digital & Certificate Authority)
  - **Become a Hacker** — *hacker mindset* (*chaining weaknesses*, *scope/permission*), enumerasi direktori, dan brute force login
  - **Become a Defender** — **Blue Team** & **Layered Defense** (*Prevention, Detection, Mitigation, Analysis, Response & Improvement*)

#### Tools, Command & Praktik Utama

- **Tools & Command**
  - Jaringan & Web: `dirb`, `ping`, `nslookup`, `nmap` (`-sT`/`-sS`), Firefox DevTools, `gobuster`, `hydra`
  - Linux CLI: `pwd`, `ls -al`, `cd`, `find`, `cat`, `whoami`, `uname -a`, `df -h`, `ssh`, `history`, `su`
  - Windows CMD: `cd`, `dir /a`, `dir /s`, `type`, `whoami`, `hostname`, `systeminfo`, `ipconfig`
  - Pemrograman & DB: Python, Node.js, SQL dasar
- **Lab Utama**
  - FakeBank (`dirb`) & simulasi serang `onlineshop.thm` (`gobuster` + `hydra`)
  - DNS lookup `website.thm`
  - TryHackMe Cloud Console (IaaS)
  - Windows Security scan file EICAR
  - SSH & privilege escalation ke `root`
  - Proyek *"Guess the Number"* (Python & JS) dan Café SQL

#### Catatan Kelengkapan

- 2 file placeholder kosong (`[GAADA]`): *Defensive Security Intro* dan *Careers in Cyber* pada modul 01.

---

### [`02-cyber-security-101`](./tryhackme/02-cyber-security-101/) — Inti Teknis Offensive, Defensive & OWASP

> **Gambaran Besar:** Jalur transisi menyeluruh yang memperdalam keterampilan praktis secara seimbang antara sisi **Offensive** dan **Defensive**—mencakup Linux/Windows/Active Directory, PowerShell & Bash scripting, analisis paket & scanning, kriptografi & password cracking, eksploitasi sistem (Metasploit/Meterpreter), web hacking & offensive tooling, hingga SOC, forensik digital, SIEM/Firewall/IDS/Vulnerability Scanner, analisis malware (REMnux/FlareVM/CAPA), dan **OWASP Top 10 (2025)**.

#### Materi yang Dipelajari

- **Memulai & Riset (Search Skills)**
  - Evaluasi kredibilitas informasi dan dokumentasi `man` pages
  - Google Dorking (`site:`, `filetype:`, `"..."`)
  - Specialized search engines: **Shodan, Censys, VirusTotal, HIBP**
  - Basis data kerentanan & exploit: **CVE, NVD, Exploit-DB, GitHub**
  - OSINT media sosial

- **Linux Fundamentals (Part 1–3)**
  - Navigasi, operator shell (`&`, `&&`, `>`, `>>`), dan pencarian teks/file
  - Akses remote **SSH** & **OpenVPN**, serta permissions (`chmod` simbolik/numerik)
  - Direktori kritis: `/etc/passwd`, `/etc/shadow`, `/var/log`, `/tmp`
  - Editor terminal (Nano, VIM) dan transfer file (`wget`, `scp`, `python3 -m http.server`)
  - Manajemen proses & service (`ps`, `top`, `kill`, `systemctl`)
  - Otomatisasi **Cron / Crontab**, manajemen paket **APT & GPG key**, dan pembacaan log sistem

- **Windows & Active Directory Fundamentals**
  - **Windows Internals & Keamanan**
    - Sistem file **NTFS**, permissions, dan **Alternate Data Streams (ADS)**
    - **UAC** (4 level), MSConfig, Computer Management (`compmgmt.msc`), Event Viewer
    - System Info (`msinfo32`), Resource Monitor (`resmon`), dan Registry Editor (5 Hive)
    - Windows Security, Defender Firewall (`WF.msc`), SmartScreen, Exploit Protection (DEP/ASLR/CFG)
    - Core Isolation, **TPM**, **BitLocker**, dan **Volume Shadow Copy (VSS)**
  - **Active Directory (AD DS)**
    - Domain Controller, Users, Machines, Security Groups, OUs, dan Delegation
    - **GPO** & SYSVOL
    - Autentikasi **Kerberos** (KDC, TGT, TGS, SPN) vs **NetNTLM** (challenge-response, SAM)
    - Struktur **Trees, Forests & Trust Relationships**

- **Command Line & Scripting**
  - **Windows CMD** — info sistem, jaringan (`netstat -abon`), manajemen file, dan proses (`tasklist`/`taskkill`)
  - **PowerShell**
    - Berbasis objek .NET dan *Verb-Noun cmdlets*
    - Pipeline (`Where-Object`, `Select-Object`, `Sort-Object`)
    - Inspeksi proses, jaringan, hash, ADS, dan remote execution (`Invoke-Command`)
  - **Linux Shells & Bash Scripting** — perbandingan Bash/Fish/Zsh; variabel, `read`, loop `for`, percabangan `if/elif`, dan script pencarian flag log otomatis

- **Networking Mendalam & Analisis Paket**
  - **Konsep & Protokol Inti**
    - Review OSI, TCP/IP, dan subnetting/CIDR
    - Protokol inti: **DHCP (DORA), ARP, ICMP, OSPF/EIGRP/BGP/RIP, NAT, DNS, WHOIS, HTTP, FTP, SMTP, POP3, IMAP**
    - Protokol aman: **SSL/TLS, Cipher Suite, HTTPS, STARTTLS, SSH/X11, SFTP vs FTPS, VPN & DNS leak**
  - **Packet Analysis & Scanning**
    - **Wireshark** — dissection 7 layer, TTL per OS, Export Objects, Expert Info, Follow Stream, dan dekripsi HTTPS via `ssl-key.log`
    - **Tcpdump** — BPF filter, TCP flags bitwise, dan inspeksi header hex/ASCII
    - **Nmap** — host discovery, `-sT/-sS/-sU`, `-O/-sV/-A`, timing `-T0..-T5`, dan format output

- **Kriptografi & Password Cracking**
  - **Kriptografi**
    - Simetris (DES/3DES/AES) vs Asimetris (**RSA, Diffie-Hellman, ECC**)
    - Matematika dasar: **XOR & Modulo**
    - **SSH Key Auth** (`authorized_keys`), Digital Signatures, PKI/CA, dan **PGP/GPG**
  - **Hashing & Cracking**
    - Algoritma hash: MD5, SHA-1/256/512, yescrypt, Bcrypt/Scrypt/Argon2 + Salt
    - Format `/etc/shadow`, Windows NTLM/SAM, dan HMAC
    - **Hashcat** (`-m`, `-a`)
    - **John the Ripper** — *wordlist, single crack mode, custom rules, unshadow*, dan konversi `zip2john / rar2john / ssh2john / gpg2john`

- **Exploitation Basics (Metasploit & Lab Mesin Nyata)**
  - **CVE-2024-21413 (Moniker Link)** — eksploitasi Outlook untuk menangkap hash NTLMv2 via **Responder** + analisis YARA & Wireshark
  - **Metasploit Framework (`msfconsole`)**
    - 7 jenis modul, inline vs staged payload, scanning & PostgreSQL workspace
    - `multi/handler` dan **msfvenom** (standalone payload & encoding)
    - **Meterpreter** — in-memory stealth, `migrate` ke `lsass.exe`, `hashdump`, `portfwd`, dan `load kiwi` (Mimikatz)
  - **Hands-on Machine Labs**
    - *Blue* — eksploitasi **MS17-010 (EternalBlue)** → upgrade Meterpreter → `getsystem` & `migrate` → `hashdump` → crack NTLM via Hashcat → 3 flags
    - *Grep* — SNI/SSL cert enum → Gobuster → GitHub commit history leak → API bypass → File Upload **Magic Bytes Bypass** (PNG + PHP webshell) → Reverse Shell → full port scan & logic flaw

- **Web Hacking & Offensive Tooling**
  - **Web Hacking**
    - Arsitektur web, HTTP/1.1–HTTP/3 (QUIC), dan Security Headers (**CSP, HSTS, X-Content-Type-Options, Referrer-Policy**)
    - **JavaScript Essentials** — DOM, minifikasi/obfuskasi, dan bypass validasi client-side
    - **SQL Fundamentals** — DDL/DML/DQL/DCL, clauses, serta fungsi agregat & string
    - **Burp Suite Basics** — Proxy, Repeater, Intruder, Scoping, CA cert HTTPS, FoxyProxy, dan bypass client-side Reflected XSS
  - **Offensive Security Tooling**
    - **Hydra** — brute-force SSH, FTP, dan HTTP POST form
    - **Gobuster** — mode `dir`, `dns`, dan `vhost`
    - **Shell Overview** — Reverse Shell, Bind Shell, Web Shell, Netcat/Ncat/Rlwrap/Socat, FIFO named pipe, command injection, dan unrestricted file upload
    - **SQL Injection & SQLMap** — Boolean-blind, Error-based, Time-based, UNION, serta cookie/POST/XHR testing

- **Defensive Security, Solusi Keamanan & Malware Tooling**
  - **Defensive Security Fundamentals**
    - **SOC Fundamentals** — 3 pilar (People/Process/Tech), level L1–L3, dan triase 5W
    - **Digital Forensics**
      - 4 fase NIST, *Chain of Custody*, *Write Blocker*, dan urutan akuisisi (RAM lalu Disk)
      - Tools: FTK Imager, Autopsy, DumpIt, Volatility, serta metadata `pdfinfo` & `exiftool`
    - **Incident Response** — SANS PICERL vs NIST 4 fase, serta Playbook vs Runbook
    - **Logs Fundamentals** — Windows Event IDs (`4624/4625/4672/4720`+), Logon Types, XPath filter, dan Apache access log
  - **Security Solutions**
    - **SIEM** — ingestion, normalisasi, korelasi, dan rule deteksi Event ID `104` / `4688`
    - **Firewall** — Stateless, Stateful, Proxy, NGFW, Windows Defender Advanced Security, dan Linux Netfilter / `ufw`
    - **IDS** — HIDS vs NIDS, Signature/Anomaly/Hybrid, serta **Snort 3** (live & PCAP rules)
    - **Vulnerability Scanners** — Nessus, Qualys, Nexpose, **OpenVAS** (Docker), CVE, dan CVSS
  - **Defensive Security Tooling**
    - **CyberChef** — recipes, encoding, extractors, dan UNIX timestamp
    - **CAPA** — static capability analysis, MITRE ATT&CK, MAEC, dan MBC
    - **REMnux** — `oledump.py` (macro VBA), `INetSim` (jaringan palsu), **Volatility 3** (memory forensics), dan `strings` pada WannaCry
    - **FlareVM** — Procmon, Process Explorer, HxD, CFF Explorer, Wireshark, PEStudio (entropy/IAT), dan FLOSS

- **Prinsip Keamanan & Karier**
  - CIA Triad, Parkerian Hexad, dan DAD Triad
  - Model keamanan: **Bell-LaPadula, Biba, Clark-Wilson**
  - **ISO/IEC 19249** — prinsip arsitektural & desain
  - **Zero Trust** & microsegmentation, serta Cloud Shared Responsibility
  - Dampak pelatihan tim keamanan dan perhitungan **ROI**

- **OWASP Top 10 (2025)**
  - **IAAA Failures**
    - **A01 Broken Access Control** — IDOR, horizontal & vertical privilege escalation
    - **A07 Authentication Failures** — *case sensitivity / account confusion*
    - **A09 Logging & Alerting Failures** — investigasi log brute-force & retensi
  - **Application Design Flaws**
    - **AS02 Security Misconfigurations** — verbose stack trace & S3 publik
    - **AS03 Software Supply Chain Failures** — dependency pihak ketiga & CI/CD
    - **AS04 Cryptographic Failures** — AES-ECB & hardcoded key (`openssl`)
    - **AS06 Insecure Design** — termasuk ancaman era AI (*Prompt Injection* & *Model Poisoning*)
  - **Insecure Data Handling**
    - **A04 Cryptographic Failures** — weak repeating XOR cipher
    - **A05 Injection** — SQLi, Command Injection, AI Prompt Injection, dan **SSTI Jinja2/Flask** RCE
    - **A08 Software/Data Integrity Failures** — **Python `pickle` Insecure Deserialization** via `__reduce__`

#### Tools, Command & Praktik Utama

- **Offensive**
  - Scanning & Web: `nmap`, `gobuster`, `hydra`, `sqlmap`, Burp Suite, `curl`
  - Eksploitasi & Shell: `msfconsole`, `msfvenom`, `responder`, `nc` / `rlwrap` / `socat`
  - Cracking & Kripto: `hashcat`, `john`, `ssh-keygen`, `gpg`, `openssl`
- **Defensive**
  - Jaringan & Monitoring: Wireshark, `tcpdump`, `tshark`, Splunk/ELK (konsep), `ufw`, Snort 3, OpenVAS (Docker)
  - Forensik & Malware: CyberChef, `capa`, `oledump.py`, `inetsim`, `vol3` (Volatility 3), `pdfinfo`, `exiftool`
  - Analisis Windows (FlareVM): Procmon, Process Explorer, HxD, CFF Explorer, PEStudio, FLOSS

#### Catatan Kelengkapan

- 4 file placeholder kosong (`[GAADA]`): *Defensive Security Intro* (modul 01 & 10), *Careers in Cyber* (modul 13), dan *NahamStore* (modul 14).

---

### [`03-junior-pentester`](./tryhackme/03-junior-pentester/) — Metodologi Pentest & Web Exploitation

> **Gambaran Besar:** Memfokuskan keterampilan ofensif secara praktis pada **metodologi penetration testing**, **pengintaian & eksploitasi kerentanan aplikasi web**, serta **penguasaan operasional Burp Suite**—penuh switch perintah, teknik bypass filter, dan contoh payload siap pakai.

#### Materi yang Dipelajari

- **Introduction to Pentesting (`2. ITP`)**
  - **Etika, Legalitas & ROE**
    - Etika vs legalitas pentest (termasuk akreditasi UK NCSC CHECK)
    - Kategori hacker: *White, Grey, Black Hat*
    - 3 komponen **Rules of Engagement (ROE)**: *Permission, Scope, Rules*
  - **Metodologi & Framework Pentest**
    - **5 Tahap Metodologi**: *Information Gathering → Enumeration/Scanning → Exploitation → Privilege Escalation → Post-Exploitation*
    - Framework industri: **OSSTMM, OWASP, NIST, NCSC CAF**
    - Tipe pengujian: **Black Box, Grey Box, White Box** (studi kasus ACME)
  - **Prinsip Keamanan**
    - *Defence in Depth*, CIA Triad, **PIM/PAM**, dan *Least Privilege*
    - Security Models: **Bell-LaPadula** vs **Biba**
    - Threat Modelling (**STRIDE**)
    - **6 Fase Incident Response**, peran CSIRT, dan matriks prioritas

- **Introduction to Web Hacking (`3. ITWH`)**
  - **Content Discovery**
    - Manual: `robots.txt`, `sitemap.xml`, MD5 hash favicon, HTTP headers, framework stack
    - OSINT: Google Dorking, Wappalyzer, Wayback Machine, GitHub, S3 Buckets
    - Automated Brute Force: **ffuf, dirb, gobuster** + SecLists
  - **Subdomain Enumeration**
    - OSINT pasif: SSL CT logs (`crt.sh`), Google search, **Sublist3r**
    - DNS brute force (**dnsrecon**)
    - **Virtual Host Discovery** — manipulasi header `Host` dengan `ffuf` & `/etc/hosts`
  - **Authentication Bypass**
    - Username enumeration & multi-wordlist brute force (`ffuf`)
    - *Logic flaw* — case-sensitive path PHP (`/adMin`) & eksploitasi reset password `$_REQUEST` via `curl`
    - **Cookie Tampering** — plain text, hash (CrackStation), dan encoding Base64 JSON
  - **IDOR**
    - Identifikasi & manipulasi *Encoded IDs*, *Hashed IDs*, dan *Unpredictable IDs*
    - Lokasi temuan: address bar, AJAX/DevTools, JS
    - *Parameter Mining* dengan **Arjun, ffuf, Burp Suite**
  - **File Inclusion (LFI & RFI)**
    - Path traversal (`../`) dan daftar file sensitif Linux/Windows
    - 6 skenario bypass LFI: *null byte* (`%00`), trailing `/.`, filter bypass `....//`, wajib prefix folder
    - **RFI → RCE** — hosting payload PHP via `python3 -m http.server`
  - **SSRF (Server-Side Request Forgery)**
    - Regular vs Blind SSRF dan 4 titik temuan
    - Parameter poisoning & open redirect
    - **Bypass Deny List** (`0.0.0.0`, `127.1`, IP desimal/oktal, `nip.io`) & **Bypass Allow List** (subdomain prefix)
    - Callback Blind SSRF: **Burp Collaborator** & RequestBin
  - **Cross-Site Scripting (XSS)**
    - 4 tipe: **Reflected, Stored, DOM-Based, Blind XSS**
    - 6 level *context-aware payload* (HTML, atribut, `<textarea>`, blok JS, bypass filter `script` & `<>`)
    - Polyglot XSS dan praktik *cookie stealing* via **Netcat** listener & **XSS Hunter Express**
  - **Command Injection**
    - Blind (time-delay `ping/sleep` & redirect output) vs Verbose
    - Shell operators (`;`, `&&`, `|`), payload Linux/Windows, bypass hex encoding, dan reverse shell via `ncat`
  - **SQL Injection (SQLi)**
    - Dasar SQL/NoSQL dan 3 tipe: **In-Band** (Error/Union), **Blind** (Boolean/Time `SLEEP()`), **Out-of-Band**
    - Enumerasi `information_schema` & `group_concat()`, auth bypass `' OR 1=1;--`
    - Remediasi (*prepared statements*) dan singgungan **SQLMap**

- **Burp Suite (`4. BS`)**
  - **Basics**
    - Edisi Community/Pro/Enterprise, Proxy (`127.0.0.1:8080`), FoxyProxy, dan Burp Browser
    - Scoping, HTTPS CA certificate, Match & Replace, dan bypass client-side XSS
  - **Repeater** — 6 area antarmuka, mode response (Pretty/Raw/Hex/Render), panel **Inspector**, dan praktik **Union-Based SQLi**
  - **Intruder**
    - Fuzzing vs brute-force vs credential stuffing
    - 4 tipe serangan: **Sniper, Battering Ram, Pitchfork, Cluster Bomb**
    - *Payload Processing* dan analisis anomali kolom **Length**
    - **Burp Macros + Session Handling Rules** untuk bypass CSRF token & rotating session cookie

#### Tools, Command & Praktik Utama

- Web Proxy & Exploitation: Burp Suite (Proxy, Repeater, Intruder, Macros), `curl`, XSS Hunter Express
- Discovery & Fuzzing: `ffuf`, `dirb`, `gobuster`, `sublist3r`, `dnsrecon`, `arjun`, `crt.sh`, SecLists
- Shell & Helper: `nc` / `ncat`, `python3 -m http.server`, CrackStation

#### Catatan Kelengkapan & Gap

- Folder dimulai dari modul `2. ITP` (modul `1` belum ada; modul lanjutan setelah Burp Suite seperti Network Security/Privilege Escalation juga belum ada).
- `3. ITWH/1-walking-an-application.md` **tertindih** (100% duplikat dari `2. ITP/2-principles-of-security.md`).
- `3. ITWH/9-race-conditions.md` **masih kosong**.

---

### [`04-soc-level-1`](./tryhackme/04-soc-level-1/) — Operasional SOC Analyst Level 1

> **Gambaran Besar:** Merangkum alur kerja operasional **SOC Level 1 Analyst** secara *end-to-end*—mulai dari posisi SOC di Blue Team, vektor serangan sistem & manusia, tata kelola internal SOC (triage, reporting 5W, eskalasi, workbook, SLA), solusi inti SOC (EDR, SIEM Splunk & Elastic, SOAR), kerangka pertahanan (Kill Chain & MITRE), hingga investigasi phishing, trafik jaringan, dan monitoring perimeter (NSM).

#### Materi yang Dipelajari

- **Pengantar Blue Team & Vektor Serangan (Blue Team Introduction)**
  - **Organisasi & Peran**
    - Struktur keamanan (Red/Blue/GRC), peran SOC (L1, L2, Engineer, Manager, IR) vs **CIRT/CSIRT/CERT**
    - Perbandingan **Internal SOC vs MSSP**
    - Alur dasar investigasi L1: SIEM → Reputation Check → Escalation → Firewall Block
  - **Systems as Attack Vectors**
    - Serangan berbasis manusia (RubberDucky, password reuse)
    - Vulnerabilities: Zero-day, CVE, CISA KEV (EternalBlue, PrintNightmare, Follina, ToolShell)
    - Supply Chain attacks (SolarWinds, 3CX)
    - Perbedaan *Vulnerability* vs *Misconfiguration*, serta mitigasi (CIS Benchmarks, patch management, WAF/IPS)
  - **Humans as Attack Vectors**
    - Social engineering (*urgency, fear, curiosity*)
    - Phishing & lampiran ber-password, fake CAPTCHA / **ClickFix**, SEO poisoning
    - Deepfake/impersonation, typosquatting, dan *anomalous login location*

- **Tata Kelola Internal SOC (SOC Team Internals)**
  - **Alert Triage**
    - Alur *Event → Log → SIEM/EDR → Alert* dan 8 properti alert (termasuk *Mark of the Web / MotW*)
    - Prioritisasi 3 langkah: New → Severity tertinggi → **paling lama dulu**
    - 9 langkah triase alert
  - **Alert Reporting & Escalation**
    - *Alert Funnel* (L1 → L2 → DFIR) dan format laporan **5W (Who, What, When, Where, Why)**
    - Kriteria eskalasi ke L2 dan analisis *process tree* (`w3wp.exe` → `revshell.exe` → enumerasi AD)
    - Protokol *crisis communication* (kompromi Slack/Teams, log gagal parsing, salah klasifikasi)
  - **Workbooks & Lookups**
    - **Identity Inventory** (AD, Entra ID, Okta, BambooHR)
    - **Asset Inventory** (Intune, Jamf, EDR) dan **Network Diagram** (NAT/subnet)
    - **SOC Workbook** 3 tahap (*Enrichment → Investigation → Escalation*) untuk login anomali, email, PowerShell, dan jaringan
  - **SOC Metrics & SLA (KPIs)**
    - *Alerts Count (AC)*, *False Positive Rate (FPR)*, *Alert Escalation Rate (AER)*, *Threat Detection Rate (TDR)*
    - Metrik waktu **MTTD, MTTA, MTTR** dan strategi perbaikannya

- **Solusi Inti SOC (Core SOC Solutions)**
  - **EDR**
    - 3 pilar (*Visibility, Detection, Response*) dan keunggulan vs AV klasik
    - 5 telemetri utama, 5 teknik deteksi, dan 5 aksi respons (CrowdStrike RTR & artefact collection)
  - **SIEM**
    - Konsep inti: pengumpulan, normalisasi, korelasi, dan detection rules (Event ID `104`, `4688`, cryptominer)
    - **Splunk** — arsitektur (*Forwarder, Indexer, Search Head*), ingestion JSON, dan dasar **SPL** (`index=`, `|`, `spath`, `search`, `stats count by`)
    - **Elastic Stack (ELK)**
      - Komponen: *Elasticsearch, Logstash, Beats (Filebeat/Winlogbeat/Packetbeat/dll.), Kibana*
      - Investigasi di *Discover*, query **KQL**, visualisasi **Lens**, dan dashboard *single pane of glass*
  - **SOAR**
    - Mengatasi *alert fatigue* & silo tools lewat *Orchestration, Automation, Response*
    - Rancangan **Phishing Playbook** & **CVE Patching Playbook**
    - Batas tugas otomatis vs keputusan manual analis (sandbox, *Approve COA*)

- **Kerangka Pertahanan Siber (Cyber Defence Frameworks)**
  - **Cyber Kill Chain (Lockheed Martin)** — 7 fase linear (*Reconnaissance → Actions on Objectives*), studi kasus Target 2013, dan keterbatasannya (*insider threat*)
  - **Unified Kill Chain (UKC)** — 18 fase non-linear/siklikal dalam 3 kelompok (**In – Through – Out**) terpetakan ke MITRE Tactic ID + Threat Modelling
  - **Ekosistem MITRE**
    - **MITRE ATT&CK** — *Tactic → Technique → Sub-technique → Procedure*, Enterprise/Mobile/ICS, ATT&CK Navigator, studi kasus Mustang Panda & APT33
    - **MITRE CAR** — analitik deteksi siap pakai (Splunk/EQL)
    - **MITRE D3FEND** — 7 taktik defensif
    - Pengenalan Caldera, MITRE Engage, AADAPT, dan ATLAS

- **Analisis & Pencegahan Phishing (Phishing Analysis)**
  - **Anatomi & Klasifikasi Email**
    - Protokol SMTP/POP3/IMAP dan header teknis (`X-Originating-Ip`, `Received`, `Return-Path`, `Authentication-Results`)
    - Ekstraksi lampiran Base64 di CyberChef dan teknik **defanging**
    - Klasifikasi ancaman: Spam, Spear Phishing, Whaling, Smishing, Vishing, BEC
  - **Studi Kasus & Investigasi Artefak**
    - Bedah 6 kasus phishing nyata: spoofing display name, URL shortener, *link manipulation*, *pixel tracking*, *credential harvesting*, lampiran berbahaya (`CVE-2017-11882`)
    - Investigasi artefak: **Messageheader, IPinfo, URLScan.io, Talos, VirusTotal, ANY.RUN, Hybrid Analysis, PhishTool**
  - **Pencegahan & SMTP Forensics**
    - Autentikasi email: **SPF, DKIM, DMARC (alignment), S/MIME**
    - Analisis trafik SMTP/IMF di **Wireshark** (kode `220/552/553`, reassembled SMTP)
    - Kontrol teknis: **SEG**, *link rewriting*, sandboxing, dan simulasi phishing

- **Analisis Trafik Jaringan & NSM (Network Traffic Analysis & Monitoring)**
  - **NTA Basics**
    - Observasi 4 layer TCP/IP (*session hijacking*, *fragmentation attack*, *ARP poisoning*)
    - **North-South** vs **East-West traffic** (lateral movement) dan TLS inspection
    - Metode observasi: Logs, **Network Tap vs Port Mirroring (SPAN)**, dan **NetFlow / IPFIX**
    - Deteksi DNS Tunneling / Beaconing
  - **Wireshark Basics** — dissection 7 layer, TTL, HTTP cache, Export Objects, UTC time, Expert Info, Display Filter, dan Follow Stream
  - **Network Security Monitoring (NSM)**
    - Arsitektur enterprise & perimeter (**DMZ**, VPN, AD)
    - Kombinasi *host-centric* + *network-centric logs*
    - Pola deteksi log: Port Scan, Brute Force, Beaconing, WAF/IDS
    - Investigasi breach 6 tahap (studi kasus Initech Corp) dengan pipeline CLI Linux & Splunk

#### Tools, Command & Praktik Utama

- **Platform SOC & SIEM:** Splunk (SPL), Elastic Stack / Kibana (KQL & Lens), EDR (CrowdStrike/Defender), SOAR, MITRE ATT&CK Navigator
- **Phishing & Threat Intel:** PhishTool, ANY.RUN, VirusTotal, URLScan.io, AbuseIPDB, Cisco Talos, dmarcian, CyberChef
- **Jaringan & Log CLI:** Wireshark, `grep` (`-oE`, `-c`), `cut`, `awk`, `sort`, `uniq -c`, `sha256sum`, `md5sum`

#### Catatan Kelengkapan

- Modul `04-cyber-defence-rameworks` dimulai dari nomor `02` (file `01` belum ada).
- Modul `06-network-traffic-analysis` (2 file) dan `07-network-security-monitoring` (1 file) masih pada tahap materi dasar/awal.

---

## 2. Coursera

Folder [`coursera/`](./coursera/) berisi catatan dari program **Google Cybersecurity Professional Certificate** (Course 1 s.d. Course 4).

---

### [`01-foundations-of-cybersecruity`](./coursera/01-foundations-of-cybersecruity/) — Course 1: Foundations of Cybersecurity

> **Status:** **Belum ada catatan `.md`**. Saat ini baru terdapat 4 kerangka subfolder modul kosong:

- `01-welcome-to-the-exciting-world-of-cybersecurity`
- `02-the-evolution-of-cybersecurity`
- `03-protect-against-threats-risks-and-vulnerabilities`
- `04-cybersecurity-tools-and-programming-languages`

---

### [`02-play-it-safe-manage-security-risks`](./coursera/02-play-it-safe-manage-security-risks/) — Course 2: Play It Safe: Manage Security Risks

> **Gambaran Besar:** Membangun pola pikir tata kelola dan manajemen risiko keamanan organisasi—mulai dari klasifikasi aset/ancaman, standar industri (CISSP, CIA Triad, NIST, OWASP, audit internal), hingga operasional harian analis menggunakan log, dashboard SIEM, SOAR, dan *incident response playbooks*.

#### Materi yang Dipelajari

- **Security Domains & Manajemen Risiko**
  - *Security posture* dan *shared responsibility*
  - **8 Domain Keamanan CISSP** (*Risk Management*, *Asset Security*, *Architecture*, *Network*, *IAM*, *Assessment*, *SecOps*, *Software Dev Security*)
  - Klasifikasi aset & PII/SPII, serta peran data (*Data Owner, Custodian, DPO*)
  - Strategi penanganan risiko: *Mitigation, Avoidance, Transference, Acceptance*
  - *Three Layers of the Web* (Surface, Deep, Dark Web)
  - Contoh kerentanan besar: Log4Shell, ProxyLogon, ZeroLogon, SSRF

- **Security Frameworks, Controls & Audit**
  - **Security Controls** — kategori (*Physical, Technical, Administrative*) dan tipe (*Preventive, Detective, Corrective, Deterrent*)
  - **Framework & Standar**
    - **CIA Triad**
    - **NIST RMF** (7 langkah), **NIST CSF** (5 fungsi inti + *Govern* di CSF 2.0), dan **NIST SP 800-53**
    - **OWASP Top 10** dan **10 Prinsip Desain Keamanan OWASP**
    - Rujukan kepatuhan: **ISO/IEC 27001, HITRUST, GDPR, HIPAA, PCI DSS**
  - **Internal Security Audit**
    - 5 elemen: *Scope & Goals, Risk Assessment, Controls Assessment, Compliance Assessment, Stakeholder Communication*
    - Studi kasus portofolio: **Botium Toys**

- **Pengantar Cybersecurity Tools (Logs, SIEM & SOAR)**
  - Perbedaan *log* (Firewall, Network, Server) vs *metrics*
  - Model hosting SIEM: *Self-hosted, Cloud-hosted, Hybrid, Cloud-native*
  - Eksplorasi dashboard **Splunk** (4 dashboard) dan **Chronicle / Google SecOps** (6 dashboard)
  - Peran **SOAR / MDR**, konsep *IOC / severity / detection rule*
  - Perbandingan software *open-source* vs *proprietary*

- **Incident Response Playbooks**
  - Konsep playbook/runbook sebagai *living document*
  - **6 Fase Incident Response Playbook**: *Preparation → Detection & Analysis → Containment → Eradication & Recovery → Post-Incident Activity → Coordination*
  - Konsep *Chain of Custody* & CSIRT/SOC
  - Latihan triase alert SIEM (skenario malware)
  - *Soft skills* analis: profil *T-shaped*, aksesibilitas, dan komunikasi lintas tim

#### Tools & Referensi Utama

- SIEM & Deteksi: Splunk, Chronicle / Google SecOps, Suricata, Wireshark, tcpdump (konseptual)
- Basis Data Kerentanan: NIST NVD, CISA KEV Catalog

#### Status

- Lengkap (4 modul, 16 file `.md` hingga penutup kursus).

---

### [`03-connect-and-protect-networks-and-network-security`](./coursera/03-connect-and-protect-networks-and-network-security/) — Course 3: Connect and Protect: Networks and Network Security

> **Gambaran Besar:** Membahas arsitektur jaringan, protokol operasional, jenis serangan jaringan (dan diagnosisnya lewat log paket), hingga strategi proaktif **security hardening** di tiga lingkungan: OS, jaringan on-premise, dan cloud.

#### Materi yang Dipelajari

- **Network Architecture**
  - Client-server, LAN vs WAN, bandwidth vs speed
  - Perangkat fisik: Hub, Switch, Router, Modem, WAP, Firewall
  - Virtualisasi, **Cloud Computing** (IaaS/PaaS/SaaS, Hybrid/Multi-cloud), dan **SDN**
  - Pemetaan **TCP/IP (4 layer)** vs **OSI (7 layer)**
  - Struktur paket & 13 field header IPv4 vs penyederhanaan IPv6, IP publik/privat, MAC address, dan port

- **Network Operations**
  - **Protokol Jaringan**
    - Komunikasi: TCP (3-way handshake), UDP, HTTP, DNS
    - Manajemen: SNMP, ICMP (`ping`), DHCP, ARP
    - Keamanan: HTTPS, SFTP, IPSec, SSH vs Telnet, NAT, POP3/IMAP/SMTP/SMTPS
    - Evolusi keamanan Wi-Fi: **WEP → WPA → WPA2 → WPA3 (SAE)** & kerentanan KRACK
  - **Infrastruktur Keamanan Operasional**
    - Firewall: Stateless, Stateful, NGFW, dan FaaS
    - VPN: Remote Access vs Site-to-Site, **WireGuard vs IPSec**, dan SD-WAN
    - **Network Segmentation & Security Zones**: Uncontrolled, **DMZ**, Internal, Restricted
    - Proxy Server (*Forward, Reverse, Email*), serta Subnetting & **CIDR**

- **Secure Against Network Intrusions**
  - **Taktik Intrusi & DFIR** — interception, backdoor (studi kasus Home Depot 2014), dan kerangka **DFIR 3Cs** (*Command, Control, Communications*)
  - **Serangan DoS / DDoS** — Botnet, **SYN Flood**, **ICMP Flood**, **Ping of Death**, studi kasus DDoS DNS 2016
  - **Sniffing & Spoofing** — **Packet Sniffing** (*Passive* vs *Active*, promiscuous mode), **IP Spoofing**, *On-path / DNS Spoofing*, *Replay Attack*, dan *Smurf Attack*
  - **Analisis Log & Pelaporan**
    - Membaca output **`tcpdump`** & **`Wireshark`** (DNS unreachable, brute-force redirect `yummyrecipesforme.com`, SYN flood Travel Agency)
    - Menyusun *Incident Report* & *Risk Assessment Report*

- **Security Hardening**
  - **OS Hardening**
    - Patch/emergency patch, baseline image, least privilege, dan physical hardening
    - Proteksi brute-force (*salting & hashing*, MFA/OTP, reCAPTCHA) dan uji isolasi VM/Sandbox
  - **Network Hardening**
    - *Defense in Depth* berlapis: **Firewall + IDS + IPS inline + Full Packet Capture + SIEM**
    - Port filtering serta maintenance rutin firewall & log
  - **Cloud Hardening**
    - *Shared Responsibility Model*, IAM, **Security Groups**, dan **Hypervisor Type 1/2 & VM Escape**
    - Flow logs, packet mirroring, **crypto-shredding**, dan manajemen kunci (**TPM, CloudHSM, FedRAMP**)
    - Portofolio analisis insiden ICMP DoS berbasis **NIST CSF**

#### Tools & Praktik Utama

- Analisis Paket: `ping`, `tcpdump` (CLI), Wireshark (TCP/HTTP)
- Pertahanan & Cloud: Firewall/NGFW/IDS/IPS, SIEM (Splunk & Chronicle), VPN (WireGuard/IPSec), VM/Sandbox, Hypervisor (ESXi/VirtualBox), TPM/CloudHSM, IPAddressGuide

#### Status

- Lengkap (4 modul, 18 file `.md` hingga penutup kursus).

---

### [`04-tools-of-the-trade-linux-and-sql`](./coursera/04-tools-of-the-trade-linux-and-sql/) — Course 4: Tools of the Trade: Linux and SQL

> **Gambaran Besar:** Transisi dari teori keamanan ke penguasaan perangkat teknis inti analis: sistem operasi, Linux, Bash shell, dan SQL. Catatan saat ini baru mencakup fondasi OS dan pengantar arsitektur Linux.

#### Materi yang Dipelajari (Sejauh Ini)

- **Introduction to Operating Systems (Lengkap)**
  - Peran OS sebagai jembatan *hardware*–*user* dan klasifikasi (*closed-source*, *partially open-source*, *open-source*)
  - Keamanan OS serta risiko **legacy OS / embedded software**
  - Alur booting: **BIOS vs UEFI → Bootloader → OS**
  - *Resource management* & Task Manager
  - Virtualisasi: **VM, Sandbox, VM escape, KVM**
  - Perbandingan **GUI vs CLI** (termasuk nilai forensik **history file** CLI)

- **The Linux Operating System (Baru Awal)**
  - Peran Linux di cybersecurity (log review, IAM, distro forensik/pentest)
  - Sejarah Linux & **GNU Public License (GPL)**
  - **Arsitektur Linux 6 lapis**: *User → Applications/Package Manager → Shell → Filesystem Hierarchy Standard (FHS) → Kernel/Drivers → Hardware*

#### Tools & Referensi Utama

- Tools & Command: Task Manager, KVM, contoh perintah CLI `chmod`, Nano (konsep)
- Buletin Kerentanan OS: MSRC, Apple Security Updates, Ubuntu CVE Report, Google Cloud Security Bulletin

#### Catatan Kelengkapan

- **Sedang berjalan (In Progress):** Modul 01 selesai (5 file), Modul 02 baru 1 file pembuka; **Modul 03 (Bash Shell)** dan **Modul 04 (Databases & SQL)** belum dicatat.

---

## 3. Network

Folder [`network/`](./network/) berisi satu catatan mendalam khusus pengalamatan jaringan: [`ip4.md`](./network/ip4.md) (**Bab 11: IPv4 Addressing and Subnetting**, Sub-Bab 11.1–11.8 bergaya kurikulum CCNA/Cisco NetAcad).

> **Gambaran Besar:** Panduan konseptual dan matematis terstruktur untuk menguasai pengalamatan IPv4 dari nol hingga perancangan subnet enterprise dengan **VLSM**, lengkap dengan konversi biner, tabel prefix, rumus siap ujian, dan studi kasus terhitung.

#### Materi yang Dipelajari

- **Struktur IPv4 & Logical AND (11.1)**
  - Network portion vs Host portion (32-bit), Subnet Mask, dan Prefix Length (`/8` s.d. `/30`)
  - Operasi **Boolean AND** biner bit-per-bit untuk mencari *Network Address*
  - 4 tipe alamat dalam 1 subnet: *Network, First Host, Last Host, Broadcast*

- **Tipe Transmisi IPv4 (11.2)**
  - **Unicast** — satu-ke-satu
  - **Broadcast** — satu-ke-semua (`255.255.255.255`, ARP/DHCP, dihentikan oleh router)
  - **Multicast** — satu-ke-banyak selektif (`224.0.0.0–239.255.255.255`)

- **Jenis Alamat IPv4 & Distribusi Global (11.3)**
  - **Public vs Private IPv4 (RFC 1918)** dan peran **NAT**
  - Alamat khusus: **Loopback** (`127.0.0.0/8`) dan **Link-Local / APIPA** (`169.254.0.0/16`)
  - Sejarah **Classful Addressing** (Class A–E) menuju **CIDR**
  - Hierarki distribusi global: **IANA → 5 RIR** (ARIN, LACNIC, RIPE NCC, AfriNIC, APNIC) → ISP

- **Network Segmentation (11.4)**
  - Konsep *Broadcast Domain* (Switch meneruskan vs Router membatasi) dan dampak *broadcast storm*
  - Strategi segmentasi berdasarkan lokasi, grup/departemen, dan jenis perangkat

- **Teknik Subnetting (11.5–11.7)**
  - Subnetting pada *octet boundary* (`/8, /16, /24`) dan di dalam oktet (`/25`–`/30`, termasuk `/30` untuk link WAN point-to-point)
  - Subnetting lintas oktet untuk `/16` dan `/8` (aturan 2 bit host terakhir tak boleh dipinjam; studi kasus ≥100 subnet → `/23` dan ≥1.000 subnet → `/18`)
  - Perancangan sesuai kebutuhan: pemisahan **Intranet (Privat + NAT)** vs **DMZ (Publik)** dan studi kasus alokasi ISP `172.16.0.0/22` ke `/26`

- **VLSM — Variable Length Subnet Mask (11.8)**
  - Mengatasi pemborosan alamat FLSM dengan *subnetting a subnet*
  - Langkah sistematis: urutkan kebutuhan terbesar ke terkecil → alokasi LAN (`/27`) → pecah sisa subnet untuk WAN (`/30`) + pemetaan interface router

- **Rumus Kunci Siap Ujian**
  - Jumlah subnet: $2^n$
  - Host usable per subnet: $2^h - 2$
  - *Block size*: $256 - \text{oktet subnet mask}$
  - Prosedur cepat 5 langkah pengerjaan soal

---

## 4. English

Folder [`english/`](./english/) berisi 10 modul catatan terstruktur untuk **Fase 1 — Beginner (Level A1)**, lengkap dengan perbandingan Bahasa Indonesia dan *error analysis* kesalahan umum.

> **Gambaran Besar:** Membangun fondasi bahasa Inggris dari nol secara progresif—mulai dari pelafalan dan kosakata dasar hingga kerangka kalimat inti (positif, negatif, dan tanya) sebagai pijakan menuju Fase 2 (Elementary / sistem *tenses*).

#### Materi yang Dipelajari (`01`–`10`)

- **Fonologi & Pelafalan (`01`)**
  - Alfabet 26 huruf (IPA, US vs UK), sifat non-fonemis, dan *silent letters*
  - Bunyi *th* (`/θ/` vs `/ð/`), *r* tanpa getaran, vokal pendek vs panjang (`ship/sheep`), dan *schwa* `/ə/`

- **Angka, Hari, Bulan & Waktu (`02`)**
  - *Cardinal* & *Ordinal numbers*, serta penekanan `-teen` vs `-ty`
  - Nama hari, bulan, dan format tanggal US vs UK
  - Membaca jam (*quarter/half past/to*, jebakan `12:00 AM` vs `12:00 PM`)

- **Personal Pronouns (`03`)**
  - 5 bentuk kata ganti: *Subject, Object, Possessive Adjective, Possessive Pronoun, Reflexive*
  - Perbandingan kontras dengan Bahasa Indonesia

- **To Be — `am / is / are` (`04`)**
  - 4 fungsi utama (identitas, sifat, lokasi, usia) dan *contractions*
  - Pola kalimat positif, negatif, Yes/No questions, dan Wh-questions
  - Kesalahan umum: menghilangkan atau menggandakan *to be* dengan verb aksi

- **Vocabulary Dasar (`05`)**
  - Kosakata warna, benda rumah/kantor, keluarga, dan profesi
  - Urutan *adjective + noun* dan aturan artikel pada profesi

- **Greetings & Introduction (`06`)**
  - Sapaan berdasarkan waktu (*Good evening* vs *Good night*) dan menanyakan kabar
  - Perkenalan diri & orang lain (formal vs informal), *farewells*, dan dialog utuh

- **Demonstratives (`07`)**
  - Matriks jarak × jumlah (`this, that, these, those`) sebagai pronoun maupun adjective

- **Articles (`08`)**
  - **`a / an`** berdasarkan **bunyi awal** (bukan huruf)
  - **`the`** untuk benda spesifik/unik/geografis dan **zero article** untuk pernyataan umum

- **Kalimat Positif, Negatif & Tanya (`09`)**
  - Pemisahan tegas jalur **to be** vs jalur **action verb (`do / does` + base verb)**
  - Pola lengkap positif, negatif, Yes/No questions, dan Wh-questions

- **Keberadaan — `There is / There are` (`10`)**
  - Konsep *dummy subject* dan penanda kuantitas (`some, any, many, much, a lot of`)
  - Perbedaan fungsi `There is / There are` vs `It is / They are`

---

## 5. Linux Labs

- Folder [`linux-labs/`](./linux-labs/) saat ini **masih kosong** (`0` file dan belum ada subfolder catatan).

---

> **Catatan File Lain di Root:** Selain 5 folder materi belajar di atas, root repositori juga berisi [`README.md`](./README.md) (deskripsi singkat repositori) dan [`SKRIP-DEMO-PER-FITUR.md`](./SKRIP-DEMO-PER-FITUR.md) (skrip demo proyek terpisah di luar catatan belajar).
