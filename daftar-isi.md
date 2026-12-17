# Daftar Isi — Learning Notes

Dokumen ini merangkum **garis besar lengkap seluruh materi yang dipelajari** di dalam repositori `learning-notes`. Struktur daftar isi sengaja dijaga ringkas di tingkat folder utama (`01`, `02`, `03`, `04`, dst.), sementara isi materinya dirangkum secara menyeluruh berdasarkan isi seluruh catatan hingga ke subfolder terdalam.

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

### [`01-pre-security`](./tryhackme/01-pre-security/) — Fondasi Teknis Cybersecurity

**Gambaran Besar:**
Membangun pondasi teknis keamanan siber dari nol sebelum masuk ke praktik keamanan yang lebih dalam. Materinya bergerak runtut dari pengenalan *offensive/defensive security*, cara kerja jaringan dan web, anatomi perangkat keras/virtualisasi/cloud, dasar sistem operasi (Linux & Windows), fondasi perangkat lunak (representasi data, encoding, Python, JavaScript, SQL), hingga prinsip keamanan (CIA Triad, kriptografi) dan simulasi awal menjadi penyerang maupun pembela.

**Apa Saja yang Dipelajari:**
- **Pengenalan Keamanan Siber:** Konsep *offensive security* (simulasi penyerang secara etis & berizin) vs *defensive security*, *enumeration / content discovery*, *directory brute force*, *broken access control*, dan *Proof of Concept (PoC)*.
- **Dasar Jaringan (Network Fundamentals):**
  - Definisi jaringan, perbedaan Internet vs WWW (ARPANET & Tim Berners-Lee), *Private* vs *Public Network*, IPv4 vs IPv6, IP Private vs IP Public, MAC Address, *MAC Spoofing*, dan diagnostik ICMP (`ping`).
  - Topologi LAN (*Star, Bus, Ring*), perangkat jaringan (Hub, Switch Layer 2, Router Layer 3, Layer 3 Switch), subnetting dasar, **ARP** (termasuk ancaman *ARP Spoofing/MitM*), dan **DHCP** (proses **DORA**).
  - **OSI Model 7 Layer** & **TCP/IP Model 4 Layer**, perbedaan **Packet** vs **Frame**, *encapsulation/decapsulation*, header IP, **TCP** (*Three-Way Handshake*, flags `SYN/ACK/FIN/RST`, 4-step teardown) vs **UDP**, port umum (`21, 22, 80, 443, 445, 3389`), serta pengenalan scan Nmap (`-sT` vs `-sS`).
  - Perluasan jaringan: **Port Forwarding**, **Firewall** (*Stateful* vs *Stateless*), **VPN** (PPP, PPTP, IPSec), dan **VLAN** (serta bedanya dengan subnetting).
- **Cara Kerja Web (How the Web Works):**
  - **DNS**: hierarki domain (Root, gTLD/ccTLD, SLD, Subdomain), jenis record (`A, AAAA, CNAME, MX, TXT`), alur resolusi 5 tahap, dan caching TTL.
  - **HTTP/HTTPS**: anatomi URL, struktur raw request/response, HTTP methods CRUD (`GET, POST, PUT, DELETE`), status codes (`1xx–5xx`), request/response headers, *Cookies* untuk mengatasi sifat *stateless*, serta *Path* vs *Query Parameters*.
  - Anatomi website (Front-End HTML5/CSS/JS vs Back-End PHP/Python/NodeJS), kerentanan web dasar (**Sensitive Data Exposure** di source code & **HTML Injection** + teknik *input sanitisation*), serta infrastruktur web (**Load Balancer**, **CDN**, **Database**, **WAF**, **Web Server** Apache/Nginx/IIS & **Virtual Hosts**).
- **Dasar Komputer, Virtualisasi & Cloud (Computer Fundamentals):**
  - Anatomi hardware (Motherboard, CPU, RAM *volatile* vs HDD/SSD *non-volatile*, GPU, PSU, NIC), relevansi keamanan (*memory forensics*, ransomware), dan **5 tahap booting** (Power → UEFI/BIOS → POST → Boot Device → Bootloader; ancaman *bootkit/firmware rootkit*).
  - Klasifikasi komputer (Desktop, Laptop, Workstation, Server 24/7 + redundansi, Smartphone, **IoT vs Embedded** berdasarkan konektivitas).
  - Model **Client-Server**, 9 core HTTP methods RFC, dan inspeksi trafik di DevTools.
  - **Virtualisasi**: Hypervisor **Type 1 (Bare-Metal)** vs **Type 2 (Hosted)**, **Virtual Machine (VM)** vs **Container (Docker)**, *snapshot*, dan monitoring resource host.
  - **Cloud Computing**: evolusi cloud, *Public/Private/Hybrid Cloud*, model layanan **IaaS / PaaS / SaaS**, konsep AWS EC2/Region, dan optimasi biaya resource.
- **Dasar Sistem Operasi (Operating System Basics):**
  - Arsitektur OS (*Kernel Space* vs *User Space*, *System Call*, HAL/driver), 5 tugas inti OS (Process, Memory, File System, User, Device management), kategori OS (Desktop, Server headless, Mobile, Embedded/RTOS, Cloud/Container).
  - **Windows GUI & Keamanan Bawaan**: tipe akun, File Explorer, Settings vs Control Panel, Task Manager (PID/Services), Windows Update, Windows Security (scan EICAR), dan Windows Defender Firewall.
  - **CLI Linux & Windows**: navigasi filesystem, pencarian file, dan pengecekan info sistem/jaringan di Terminal Linux maupun CMD Windows.
  - **OS Security**: 3 celah utama (password lemah/top 20 NCSC, weak file permissions & *least privilege*, Trojan & Ransomware) serta alur serangan berantai menuju akses `root`.
- **Dasar Perangkat Lunak & Data (Software Basics):**
  - **Representasi Data**: biner, desimal, heksadesimal, oktal, bit/byte, dan warna RGB (3-bit & 24-bit True Color hex).
  - **Data Encoding**: ASCII, Extended ASCII (`ISO-8859`, `Windows-1252`), **Unicode** (`U+XXXX`), dan perbandingan **UTF-8 / UTF-16 / UTF-32**.
  - **Dasar Pemrograman**: variabel, kondisional, loop, dan validasi input Regex lewat proyek mini *"Guess the Number"* di **Python** dan **JavaScript (Node.js)**.
  - **Dasar Database & SQL**: tabel relasional (kolom/baris), integritas data, dan query `SELECT`, `FROM`, `WHERE`, `ORDER BY ASC/DESC`.
- **Serangan & Pertahanan (Attacks and Defenses):**
  - **CIA Triad** sebagai pola pikir analisis insiden.
  - **Kriptografi Dasar**: *plaintext/ciphertext/key/algorithm*, simetris (Caesar Cipher, AES, *Key Distribution Problem*), asimetris (Public/Private key), **Hybrid Encryption** (HTTPS/VPN), dan **PKI** (Sertifikat Digital & Certificate Authority).
  - **Become a Hacker & Become a Defender**: *hacker mindset* (*chaining weaknesses*, *scope/permission*), enumerasi & brute force login, vs **Blue Team / Layered Defense** (*Prevention, Detection, Mitigation, Analysis, Response & Improvement*).

**Tools, Command & Praktik Utama:**
- Tools & Command: `dirb`, `ping`, `nslookup`, `nmap` (konsep `-sT`/`-sS`), Firefox DevTools, Linux CLI (`pwd, ls -al, cd, find, cat, whoami, uname -a, df -h, ssh, history, su`), Windows CMD (`cd, dir /a, dir /s, type, whoami, hostname, systeminfo, ipconfig`), Python & Node.js, SQL dasar, `gobuster`, `hydra`.
- Lab Utama: FakeBank (`dirb`), DNS lookup `website.thm`, TryHackMe Cloud Console (IaaS), Windows Security scan file EICAR, SSH & privilege escalation ke `root`, proyek *Guess the Number* (Python & JS), Café SQL, serta simulasi serang `onlineshop.thm` (Gobuster + Hydra).

**Catatan Kelengkapan:**
- 2 file placeholder kosong (`[GAADA]`): *Defensive Security Intro* dan *Careers in Cyber* pada modul 01.

---

### [`02-cyber-security-101`](./tryhackme/02-cyber-security-101/) — Inti Teknis Offensive, Defensive & OWASP

**Gambaran Besar:**
Jalur transisi menyeluruh yang memperdalam seluruh keterampilan praktis cybersecurity secara seimbang antara sisi **Offensive** dan **Defensive**. Di sini materi tidak lagi sekadar pengantar, melainkan masuk ke penguasaan administrasi Linux/Windows/Active Directory, PowerShell & Bash scripting, analisis paket jaringan & scanning, kriptografi & password cracking, eksploitasi sistem (Metasploit/Meterpreter), web hacking & tooling ofensif, hingga operasi SOC, forensik digital, SIEM/Firewall/IDS/Vulnerability Scanner, analisis malware (REMnux/FlareVM/CAPA), dan **OWASP Top 10 (2025)**.

**Apa Saja yang Dipelajari:**
- **Memulai & Riset (Search Skills):** Evaluasi kredibilitas informasi, Google Dorking (`site:`, `filetype:`, `"..."`), specialized search engines (**Shodan, Censys, VirusTotal, HIBP**), basis data **CVE/NVD/Exploit-DB/GitHub**, OSINT media sosial, dan dokumentasi `man` pages.
- **Linux Fundamentals (Part 1–3):** Navigasi, operator shell (`&`, `&&`, `>`, `>>`), pencarian teks/file, **SSH & OpenVPN**, permissions (`chmod` simbolik/numerik), direktori kritis (`/etc/passwd`, `/etc/shadow`, `/var/log`, `/tmp`), editor Nano/VIM, transfer file (`wget, scp, python3 -m http.server`), manajemen proses & service (`ps, top, kill, systemctl`), **Cron/Crontab**, **APT & GPG key**, serta pembacaan log sistem.
- **Windows & Active Directory Fundamentals:**
  - Sistem file **NTFS**, permissions, **Alternate Data Streams (ADS)**, **UAC** (4 level), MSConfig, Computer Management (`compmgmt.msc`), Event Viewer, System Info (`msinfo32`), Resource Monitor (`resmon`), Registry Editor (5 Hive), Windows Security, Defender Firewall (`WF.msc`), SmartScreen, Exploit Protection (DEP/ASLR/CFG), Core Isolation, **TPM**, **BitLocker**, dan **Volume Shadow Copy (VSS)**.
  - **Active Directory (AD DS):** Domain Controller, Users/Machines/Security Groups/OUs, Delegation, **GPO** & SYSVOL, mekanisme autentikasi **Kerberos** (KDC, TGT, TGS, SPN) vs **NetNTLM** (challenge-response, SAM), serta struktur **Trees, Forests & Trust Relationships**.
- **Command Line & Scripting:**
  - **Windows CMD** (sistem, jaringan, `netstat -abon`, manajemen file & proses `tasklist/taskkill`).
  - **PowerShell** (berbasis objek .NET, *Verb-Noun cmdlets*, pipeline `Where-Object`/`Select-Object`/`Sort-Object`, inspeksi proses/jaringan/hash/ADS, dan eksekusi remote `Invoke-Command`).
  - **Linux Shells** (perbandingan Bash, Fish, Zsh) dan **Bash Scripting** (variabel, input `read`, loop `for`, percabangan `if/elif`, script pencarian flag log otomatis).
- **Networking Mendalam & Paket Analisis:**
  - Review OSI & TCP/IP, subnetting/CIDR, protokol inti (**DHCP/DORA, ARP, ICMP, OSPF/EIGRP/BGP/RIP, NAT, DNS, WHOIS, HTTP, FTP, SMTP, POP3, IMAP**) dan protokol aman (**SSL/TLS, Cipher Suite, HTTPS, STARTTLS, SSH/X11, SFTP vs FTPS, VPN & DNS leak**).
  - Operasional penuh **Wireshark** (dissection 7 layer, TTL per OS, Export Objects, Expert Info, Follow Stream, dekripsi HTTPS via `ssl-key.log`), **Tcpdump** (BPF filter, TCP flags bitwise, inspeksi header hex/ASCII), dan **Nmap** (host discovery, `-sT/-sS/-sU`, `-O/-sV/-A`, timing `-T0..-T5`, format output).
- **Kriptografi & Password Cracking:**
  - Kriptografi simetris (DES/3DES/AES) vs asimetris (**RSA, Diffie-Hellman, ECC**), operasi matematika **XOR & Modulo**, **SSH Key Auth** (`authorized_keys`), Digital Signatures, PKI/CA, dan **PGP/GPG**.
  - **Hashing** (MD5, SHA-1/256/512, yescrypt, Bcrypt/Scrypt/Argon2 + Salt, format `/etc/shadow`, Windows NTLM/SAM, HMAC) dan teknik cracking dengan **Hashcat** (`-m`, `-a`) serta **John the Ripper** (*wordlist, single crack mode, custom rules, unshadow, zip2john/rar2john/ssh2john/gpg2john*).
- **Exploitation Basics (Metasploit & Lab Mesin Nyata):**
  - Eksploitasi **CVE-2024-21413 (Moniker Link)** pada Outlook untuk menangkap hash NTLMv2 via **Responder** + analisis YARA & Wireshark.
  - **Metasploit Framework (`msfconsole`)**: 7 jenis modul, inline vs staged payload, scanning & PostgreSQL workspace, `multi/handler`, **msfvenom** (standalone payload & encoding), serta **Meterpreter** (in-memory stealth, `migrate` ke `lsass.exe`, `hashdump`, `portfwd`, dan ekstensi `load kiwi` / Mimikatz).
  - **Hands-on Machine Labs:**
    - *Blue*: eksploitasi **MS17-010 (EternalBlue)** → upgrade Meterpreter → `getsystem` & `migrate` → `hashdump` → crack NTLM via Hashcat → 3 flags.
    - *Grep*: SNI/SSL cert enum → Gobuster → GitHub commit history leak → API bypass → File Upload **Magic Bytes Bypass** (PNG + PHP webshell) → Reverse Shell → full port scan & logic flaw.
- **Web Hacking & Offensive Tooling:**
  - Arsitektur web, HTTP/1.1–HTTP/3 (QUIC), Security Headers (**CSP, HSTS, X-Content-Type-Options, Referrer-Policy**), **JavaScript Essentials** (DOM, minifikasi/obfuskasi, bypass validasi client-side), **SQL Fundamentals** (DDL/DML/DQL/DCL, clauses, fungsi agregat & string), dan **Burp Suite Basics** (Proxy, Repeater, Intruder, Scoping, CA cert HTTPS, FoxyProxy, bypass client-side Reflected XSS).
  - Tooling ofensif: **Hydra** (brute-force SSH/FTP/HTTP POST form), **Gobuster** (mode `dir`, `dns`, `vhost`), **Shell Overview** (Reverse Shell, Bind Shell, Web Shell, Netcat/Ncat/Rlwrap/Socat, FIFO named pipe, command injection & unrestricted file upload), serta **SQL Injection & SQLMap** (Boolean-blind, Error-based, Time-based, UNION, cookie/POST/XHR testing).
- **Defensive Security, Solusi Keamanan & Malware Tooling:**
  - **SOC Fundamentals** (3 pilar People/Process/Tech, L1–L3, triase 5W), **Digital Forensics** (4 fase NIST, *Chain of Custody*, *Write Blocker*, urutan akuisisi RAM lalu Disk, FTK Imager/Autopsy/DumpIt/Volatility, metadata `pdfinfo` & `exiftool`), **Incident Response** (SANS PICERL vs NIST 4 fase, Playbook vs Runbook), dan **Logs Fundamentals** (Windows Event IDs `4624/4625/4672/4720`+, Logon Types, XPath filter, Apache access log).
  - **Security Solutions:** **SIEM** (ingestion, normalisasi, korelasi, rule deteksi Event ID `104`/`4688`), **Firewall** (Stateless/Stateful/Proxy/NGFW, Windows Defender Advanced Security, Linux Netfilter/`ufw`), **IDS** (HIDS/NIDS, Signature/Anomaly/Hybrid, **Snort 3** live & PCAP rules), dan **Vulnerability Scanners** (Nessus, Qualys, Nexpose, **OpenVAS** via Docker, CVE & CVSS).
  - **Defensive Security Tooling:** **CyberChef** (recipes, encoding/extractors/UNIX timestamp), **CAPA** (static capability analysis, MITRE ATT&CK, MAEC, MBC), **REMnux** (`oledump.py` macro VBA, `INetSim` jaringan palsu, **Volatility 3** memory forensics & `strings` pada WannaCry), dan **FlareVM** (Procmon, Process Explorer, HxD, CFF Explorer, Wireshark, PEStudio entropy/IAT, FLOSS).
- **Prinsip Keamanan & Karier:** CIA Triad, Parkerian Hexad, DAD Triad, model keamanan (**Bell-LaPadula, Biba, Clark-Wilson**), **ISO/IEC 19249** (prinsip arsitektur & desain), **Zero Trust** & microsegmentation, Cloud Shared Responsibility, serta dampak & perhitungan **ROI** pelatihan tim keamanan.
- **OWASP Top 10 (2025):**
  - *IAAA Failures*: **A01 Broken Access Control** (IDOR, horizontal/vertical privesc), **A07 Authentication Failures** (*case sensitivity / account confusion*), **A09 Logging & Alerting Failures**.
  - *Application Design Flaws*: **AS02 Security Misconfigurations** (verbose stack trace, S3 publik), **AS03 Software Supply Chain Failures**, **AS04 Cryptographic Failures** (AES-ECB & hardcoded key via `openssl`), **AS06 Insecure Design** (termasuk ancaman era AI: *Prompt Injection* & *Model Poisoning*).
  - *Insecure Data Handling*: **A04 Cryptographic Failures** (weak repeating XOR cipher), **A05 Injection** (SQLi, Command Injection, AI Prompt Injection, dan **SSTI Jinja2/Flask** RCE), serta **A08 Software/Data Integrity Failures** (**Python `pickle` Insecure Deserialization** via `__reduce__`).

**Tools, Command & Praktik Utama:**
- Offensive: `nmap`, `gobuster`, `hydra`, `sqlmap`, `msfconsole`, `msfvenom`, `responder`, `hashcat`, `john`, `nc`/`rlwrap`/`socat`, Burp Suite, `curl`, `ssh-keygen`, `gpg`, `openssl`.
- Defensive: Wireshark, `tcpdump`, `tshark`, Splunk/ELK (konsep), `ufw`, Snort 3, OpenVAS (Docker), CyberChef, `capa`, `oledump.py`, `inetsim`, `vol3` (Volatility 3), `pdfinfo`, `exiftool`, Procmon, Process Explorer, HxD, CFF Explorer, PEStudio, FLOSS.

**Catatan Kelengkapan:**
- 4 file placeholder kosong (`[GAADA]`): *Defensive Security Intro* (modul 01 & 10), *Careers in Cyber* (modul 13), dan *NahamStore* (modul 14).

---

### [`03-junior-pentester`](./tryhackme/03-junior-pentester/) — Metodologi Pentest & Web Exploitation

**Gambaran Besar:**
Memfokuskan keterampilan ofensif secara praktis pada **metodologi penetration testing**, **pengintaian & eksploitasi kerentanan aplikasi web**, serta **penguasaan operasional Burp Suite**. Catatannya bersifat langsung pakai (*hands-on*) dengan detail switch perintah, jenis bypass filter, dan contoh payload nyata.

**Apa Saja yang Dipelajari:**
- **Introduction to Pentesting (`2. ITP`):**
  - Etika & legalitas pentest (termasuk akreditasi UK NCSC CHECK), kategori hacker (*White/Grey/Black Hat*), dan 3 komponen **Rules of Engagement (ROE)** (*Permission, Scope, Rules*).
  - **5 Tahap Metodologi Pentest** (*Information Gathering → Enumeration/Scanning → Exploitation → Privilege Escalation → Post-Exploitation*), framework industri (**OSSTMM, OWASP, NIST, NCSC CAF**), tipe pengujian (**Black/Grey/White Box**), dan studi kasus pentest ACME.
  - Prinsip Keamanan: *Defence in Depth*, CIA Triad, **PIM/PAM & Least Privilege**, Security Models (**Bell-LaPadula** vs **Biba**), Threat Modelling (**STRIDE**), dan **6 Fase Incident Response** beserta peran CSIRT & matriks prioritas.
- **Introduction to Web Hacking (`3. ITWH`):**
  - **Content Discovery:** Manual (`robots.txt`, `sitemap.xml`, MD5 hash favicon, HTTP headers, framework stack), OSINT (Google Dorking, Wappalyzer, Wayback Machine, GitHub, S3 Buckets), dan Automated Brute Force (**ffuf, dirb, gobuster** + SecLists).
  - **Subdomain Enumeration:** OSINT pasif (SSL CT logs `crt.sh`, Google search, **Sublist3r**), DNS brute force (**dnsrecon**), dan **Virtual Host Discovery** (manipulasi header `Host` dengan `ffuf` & `/etc/hosts`).
  - **Authentication Bypass:** Username enumeration & multi-wordlist brute force (`ffuf`), *logic flaw* (case-sensitive path PHP `/adMin`, eksploitasi reset password `$_REQUEST` via `curl`), dan **Cookie Tampering** (plain text, hash/CrackStation, encoding Base64 JSON).
  - **IDOR:** Identifikasi & manipulasi *Encoded IDs*, *Hashed IDs*, dan *Unpredictable IDs* via address bar, AJAX/DevTools, JS, serta *Parameter Mining* (**Arjun, ffuf, Burp Suite**).
  - **File Inclusion (LFI & RFI):** Path traversal (`../`), daftar file sensitif Linux/Windows, 6 skenario bypass LFI (*null byte `%00`*, trailing `/.`, filter bypass `....//`, wajib prefix folder), hingga **RFI → RCE** (hosting payload PHP via `python3 -m http.server`).
  - **SSRF (Server-Side Request Forgery):** Regular vs Blind SSRF, 4 titik temuan, parameter poisoning & open redirect, **bypass Deny List** (`0.0.0.0`, `127.1`, desimal/oktal IP, `nip.io`) & **bypass Allow List** (subdomain prefix), serta callback Blind SSRF (**Burp Collaborator**, RequestBin).
  - **Cross-Site Scripting (XSS):** 4 tipe (**Reflected, Stored, DOM-Based, Blind XSS**), 6 level *context-aware payload* (HTML, atribut, `<textarea>`, blok JS, bypass filter `script` & `<>`), Polyglot XSS, dan praktik *session/cookie stealing* dengan **Netcat** listener & **XSS Hunter Express**.
  - **Command Injection:** Blind (time-delay `ping/sleep` & redirect output) vs Verbose, shell operators (`;`, `&&`, `|`), payload Linux/Windows, bypass hex encoding, dan reverse shell via `ncat`.
  - **SQL Injection (SQLi):** Dasar SQL/NoSQL, 3 tipe (**In-Band** Error/Union-based, **Blind** Boolean/Time-based `SLEEP()`, **Out-of-Band**), enumerasi `information_schema` & `group_concat()`, auth bypass `' OR 1=1;--`, remediasi (*prepared statements*), dan singgungan **SQLMap**.
- **Burp Suite (`4. BS`):**
  - **Basics:** Edisi Community/Pro/Enterprise, modul inti, Proxy (`127.0.0.1:8080`), FoxyProxy, Burp Browser, Scoping, HTTPS CA certificate, Match & Replace, dan bypass client-side XSS.
  - **Repeater:** 6 area antarmuka, mode response (Pretty/Raw/Hex/Render), panel **Inspector**, dan praktik **Union-Based SQLi** langsung melalui Repeater.
  - **Intruder:** Fuzzing vs brute-force vs credential stuffing, 4 tipe serangan (**Sniper, Battering Ram, Pitchfork, Cluster Bomb**), *Payload Processing*, analisis anomali kolom **Length**, dan konfigurasi **Burp Macros + Session Handling Rules** untuk bypass CSRF token & rotating session cookie.

**Tools, Command & Praktik Utama:**
- Tools: Burp Suite (Proxy, Repeater, Intruder, Macros), `ffuf`, `dirb`, `gobuster`, `curl`, `sublist3r`, `dnsrecon`, `arjun`, `nc`/`ncat`, `python3 -m http.server`, `crt.sh`, CrackStation, XSS Hunter Express, SecLists.

**Catatan Kelengkapan & Gap:**
- Folder dimulai dari modul `2. ITP` (modul `1` belum ada; modul lanjutan Jr Pentester setelah Burp Suite seperti Network Security/Privilege Escalation juga belum ada).
- File `3. ITWH/1-walking-an-application.md` isinya **tertindih** (100% duplikat dari `2. ITP/2-principles-of-security.md`).
- File `3. ITWH/9-race-conditions.md` **masih kosong** (belum ada catatan).

---

### [`04-soc-level-1`](./tryhackme/04-soc-level-1/) — Operasional SOC Analyst Level 1

**Gambaran Besar:**
Merangkum alur kerja operasional seorang **SOC Level 1 (Junior Security) Analyst** secara *end-to-end*: mulai dari posisi SOC di dalam Blue Team, vektor serangan terhadap sistem maupun manusia, tata kelola internal SOC (alert triage, pelaporan 5W, eskalasi, workbook/lookup, dan metrik SLA), pengoperasian teknologi inti SOC (EDR, SIEM Splunk & Elastic, SOAR), kerangka kerja pertahanan siber (Kill Chain & ekosistem MITRE), hingga investigasi mendalam phishing, trafik jaringan, dan monitoring perimeter (NSM).

**Apa Saja yang Dipelajari:**
- **Pengantar Blue Team & Vektor Serangan (Blue Team Introduction):**
  - Struktur organisasi keamanan (Red/Blue/GRC), peran SOC (L1, L2, Engineer, Manager, IR) vs **CIRT/CSIRT/CERT**, perbandingan **Internal SOC vs MSSP**, dan alur dasar investigasi L1 (SIEM → Reputation Check → Escalation → Firewall Block).
  - **Systems as Attack Vectors:** Serangan berbasis manusia (RubberDucky, password reuse), vulnerabilities (Zero-day, CVE, CISA KEV: EternalBlue, PrintNightmare, Follina, ToolShell), Supply Chain attacks (SolarWinds, 3CX), perbedaan *Vulnerability* vs *Misconfiguration*, serta mitigasi (CIS Benchmarks, patch management, WAF/IPS).
  - **Humans as Attack Vectors:** Social engineering (*urgency/fear/curiosity*), phishing & lampiran ber-password, fake CAPTCHA/**ClickFix**, SEO poisoning, deepfake/impersonation, typosquatting, dan *anomalous login location*.
- **Tata Kelola Internal SOC (SOC Team Internals):**
  - **Alert Triage:** Alur *Event → Log → SIEM/EDR → Alert*, 8 properti alert (termasuk *Mark of the Web / MotW*), prioritisasi 3 langkah (New → Severity tertinggi → **paling lama dulu**), dan 9 langkah triase.
  - **Alert Reporting & Escalation:** *Alert Funnel* (L1 → L2 → DFIR), format laporan **5W (Who, What, When, Where, Why)**, kriteria eskalasi ke L2, analisis *process tree* (`w3wp.exe` → `revshell.exe` → enumerasi AD), dan protokol *crisis communication* (kompromi Slack/Teams, log gagal parsing, salah klasifikasi).
  - **Workbooks & Lookups:** Penggunaan **Identity Inventory** (AD/Entra ID/Okta/BambooHR), **Asset Inventory** (Intune/Jamf/EDR), **Network Diagram** (NAT/subnet), dan **SOC Workbook** 3 tahap (*Enrichment → Investigation → Escalation*) untuk skenario login anomali, email, PowerShell, dan jaringan.
  - **SOC Metrics & SLA (KPIs):** *Alerts Count (AC)*, *False Positive Rate (FPR)*, *Alert Escalation Rate (AER)*, *Threat Detection Rate (TDR)*, serta metrik waktu **MTTD, MTTA, MTTR** dan strategi perbaikannya.
- **Solusi Inti SOC (Core SOC Solutions):**
  - **EDR:** 3 pilar (*Visibility, Detection, Response*), keunggulan vs AV klasik, 5 telemetri utama, 5 teknik deteksi, dan 5 aksi respons (termasuk CrowdStrike RTR & artefact collection).
  - **SIEM (Konsep, Splunk & Elastic/ELK):**
    - Pengumpulan, normalisasi, korelasi, dan detection rules (Windows Event ID `104`, `4688`, deteksi cryptominer).
    - **Splunk:** Arsitektur (*Forwarder, Indexer, Search Head*), ingestion JSON, dan dasar **SPL** (`index=`, `|`, `spath`, `search`, `stats count by`).
    - **Elastic Stack (ELK):** *Elasticsearch, Logstash, Beats (Filebeat/Winlogbeat/Packetbeat/dll.), Kibana*, tab *Discover*, query **KQL** (`AND/OR/NOT`, wildcard, field-based), serta visualisasi **Lens** & dashboard *single pane of glass*.
  - **SOAR:** Mengatasi *alert fatigue* & silo tools lewat *Orchestration, Automation, Response*, rancangan **Phishing Playbook** & **CVE Patching Playbook**, serta pemisahan tugas otomatis vs keputusan manual analis (sandbox, *Approve COA*).
- **Kerangka Pertahanan Siber (Cyber Defence Frameworks):**
  - **Cyber Kill Chain (Lockheed Martin):** 7 fase linear (*Reconnaissance → Actions on Objectives*), studi kasus breach Target 2013, dan keterbatasannya (termasuk *insider threat*).
  - **Unified Kill Chain (UKC):** 18 fase non-linear/siklikal dalam 3 kelompok besar (**In – Through – Out**) yang dipetakan ke MITRE Tactic ID, ditambah Threat Modelling.
  - **Ekosistem MITRE:** **MITRE ATT&CK** (*Tactic → Technique → Sub-technique → Procedure*, Enterprise/Mobile/ICS, ATT&CK Navigator, studi kasus Mustang Panda & APT33), **MITRE CAR** (analitik deteksi siap pakai Splunk/EQL), **MITRE D3FEND** (7 taktik defensif), serta pengenalan Caldera, MITRE Engage, AADAPT, dan ATLAS.
- **Analisis & Pencegahan Phishing (Phishing Analysis):**
  - Anatomi email (SMTP/POP3/IMAP, header teknis `X-Originating-Ip`, `Received`, `Return-Path`, `Authentication-Results`), ekstraksi lampiran Base64 di CyberChef, klasifikasi ancaman (Spam, Spear Phishing, Whaling, Smishing, Vishing, BEC), dan **defanging**.
  - Bedah 6 studi kasus phishing nyata (spoofing display name, URL shortener, *link manipulation*, *pixel tracking*, *credential harvesting*, lampiran berbahaya termasuk `CVE-2017-11882`).
  - Investigasi artefak menggunakan **Messageheader, IPinfo, URLScan.io, Talos, VirusTotal, ANY.RUN, Hybrid Analysis, PhishTool**.
  - **Pencegahan & SMTP Forensics:** Konfigurasi & verifikasi **SPF, DKIM, DMARC (alignment), S/MIME**, analisis trafik SMTP/IMF di **Wireshark** (kode respons `220/552/553`, reassembled SMTP), serta **SEG** & simulasi phishing.
- **Analisis Trafik Jaringan & NSM (Network Traffic Analysis & Monitoring):**
  - **NTA Basics:** Observasi 4 layer TCP/IP (*session hijacking*, *fragmentation attack*, *ARP poisoning*), **North-South** vs **East-West traffic** (lateral movement), TLS inspection, metode observasi (Logs, **Network Tap vs Port Mirroring/SPAN**, **NetFlow/IPFIX**), dan deteksi DNS Tunneling/Beaconing.
  - **Wireshark Basics:** Dissection 7 layer, TTL, HTTP cache, Export Objects, UTC time, Expert Info, Display Filter, dan Follow Stream.
  - **Network Security Monitoring (NSM):** Arsitektur enterprise & perimeter (**DMZ**, VPN, AD), kombinasi *host-centric* + *network-centric logs*, pola deteksi log (Port Scan, Brute Force, Beaconing, WAF/IDS), serta investigasi breach 6 tahap (studi kasus Initech Corp) menggunakan pipeline CLI Linux & Splunk.

**Tools, Command & Praktik Utama:**
- Platform & Tools: Splunk (SPL), Elastic Stack/Kibana (KQL & Lens), EDR (CrowdStrike/Defender), SOAR, Wireshark, CyberChef, PhishTool, ANY.RUN, VirusTotal, URLScan.io, AbuseIPDB, Cisco Talos, dmarcian, MITRE ATT&CK Navigator.
- Command CLI Investigasi Log: `grep` (`-oE`, `-c`), `cut`, `awk`, `sort`, `uniq -c`, `sha256sum`, `md5sum`.

**Catatan Kelengkapan:**
- Modul `04-cyber-defence-rameworks` dimulai dari nomor `02` (file `01` belum ada).
- Modul `06-network-traffic-analysis` (2 file) dan `07-network-security-monitoring` (1 file) masih pada tahap materi dasar/awal.

---

## 2. Coursera

Folder [`coursera/`](./coursera/) berisi catatan dari program **Google Cybersecurity Professional Certificate** (Course 1 s.d. Course 4).

### [`01-foundations-of-cybersecruity`](./coursera/01-foundations-of-cybersecruity/) — Course 1: Foundations of Cybersecurity

**Status:** **Belum ada catatan `.md`**. Saat ini hanya terdapat 4 kerangka subfolder modul kosong:
- `01-welcome-to-the-exciting-world-of-cybersecurity`
- `02-the-evolution-of-cybersecurity`
- `03-protect-against-threats-risks-and-vulnerabilities`
- `04-cybersecurity-tools-and-programming-languages`

---

### [`02-play-it-safe-manage-security-risks`](./coursera/02-play-it-safe-manage-security-risks/) — Course 2: Play It Safe: Manage Security Risks

**Gambaran Besar:**
Membangun pola pikir tata kelola dan manajemen risiko keamanan organisasi secara menyeluruh—mulai dari klasifikasi aset/ancaman, standar industri (CISSP, CIA Triad, NIST, OWASP, audit internal), hingga operasional harian analis menggunakan log, dashboard SIEM, SOAR, dan *incident response playbooks*.

**Apa Saja yang Dipelajari:**
- **Security Domains & Manajemen Risiko:** *Security posture*, *shared responsibility*, **8 Domain Keamanan CISSP** (dari *Risk Management* & *Asset Security* hingga *IAM*, *SecOps*, dan *Software Dev Security*), klasifikasi aset & PII/SPII, peran data (*Data Owner, Custodian, DPO*), strategi penanganan risiko (*Mitigation, Avoidance, Transference, Acceptance*), *Three Layers of the Web* (Surface/Deep/Dark Web), serta kerentanan besar (Log4Shell, ProxyLogon, ZeroLogon, SSRF).
- **Security Frameworks, Controls & Audit:**
  - Kategori kontrol (*Physical, Technical, Administrative*) & tipe kontrol (*Preventive, Detective, Corrective, Deterrent*).
  - **CIA Triad**, **NIST RMF** (7 langkah), **NIST CSF** (5 fungsi inti + tambahan *Govern* di CSF 2.0), **NIST SP 800-53**, **OWASP Top 10** & **10 Prinsip Desain Keamanan OWASP**, serta rujukan **ISO/IEC 27001, HITRUST, GDPR, HIPAA, PCI DSS**.
  - **Internal Security Audit** (5 elemen: *Scope & Goals, Risk Assessment, Controls Assessment, Compliance Assessment, Stakeholder Communication*) melalui studi kasus portofolio **Botium Toys**.
- **Pengantar Cybersecurity Tools (Logs, SIEM & SOAR):** Perbedaan *log* (Firewall, Network, Server) vs *metrics*, arsitektur hosting SIEM (*Self-hosted, Cloud-hosted, Hybrid, Cloud-native*), eksplorasi dashboard **Splunk** & **Chronicle (Google SecOps)**, peran **SOAR/MDR**, konsep *IOC/severity/detection rule*, serta perbandingan software *open-source* vs *proprietary*.
- **Incident Response Playbooks:** Konsep playbook/runbook sebagai *living document*, **6 Fase Incident Response Playbook** (*Preparation → Detection & Analysis → Containment → Eradication & Recovery → Post-Incident Activity → Coordination*), konsep *Chain of Custody* & CSIRT/SOC, latihan triase alert SIEM (skenario malware), serta *soft skills* analis (*T-shaped profile*, aksesibilitas, komunikasi lintas tim).

**Tools & Referensi Utama:**
- Splunk (4 dashboard utama), Chronicle / Google SecOps (6 dashboard utama), Suricata, Wireshark, tcpdump (pengantar konseptual), NIST NVD, CISA KEV Catalog.

**Status:** Lengkap (4 modul, 16 file `.md` hingga penutup kursus).

---

### [`03-connect-and-protect-networks-and-network-security`](./coursera/03-connect-and-protect-networks-and-network-security/) — Course 3: Connect and Protect: Networks and Network Security

**Gambaran Besar:**
Membahas arsitektur jaringan, protokol operasional, jenis-jenis serangan jaringan (beserta cara mendiagnosisnya melalui log paket), hingga strategi proaktif **security hardening** di tiga lingkungan sekaligus: sistem operasi (OS), jaringan on-premise, dan cloud.

**Apa Saja yang Dipelajari:**
- **Network Architecture:** Client-server, LAN vs WAN, bandwidth vs speed, perangkat fisik (Hub, Switch, Router, Modem, WAP, Firewall), virtualisasi, **Cloud Computing** (IaaS/PaaS/SaaS, Hybrid/Multi-cloud) & **SDN**, pemetaan **TCP/IP (4 layer)** vs **OSI (7 layer)**, struktur paket & 13 field header IPv4 vs penyederhanaan IPv6, IP publik/privat, MAC address, dan port.
- **Network Operations:**
  - Protokol komunikasi (TCP 3-way handshake, UDP, HTTP, DNS), manajemen (SNMP, ICMP/`ping`, DHCP, ARP), keamanan (HTTPS, SFTP, IPSec, SSH vs Telnet, NAT, POP3/IMAP/SMTP/SMTPS), serta evolusi keamanan Wi-Fi (**WEP → WPA → WPA2 → WPA3/SAE** & kerentanan KRACK).
  - Operasional keamanan: Firewall (Stateless/Stateful/NGFW/FaaS), VPN (Remote Access vs Site-to-Site, **WireGuard vs IPSec**, SD-WAN), **Network Segmentation & Security Zones** (Uncontrolled, **DMZ**, Internal, Restricted), Proxy Server (*Forward, Reverse, Email*), serta Subnetting & **CIDR**.
- **Secure Against Network Intrusions:**
  - Taktik intrusi (interception, backdoor, studi kasus Home Depot 2014) dan kerangka **DFIR 3Cs** (*Command, Control, Communications*).
  - Serangan **DoS/DDoS** (Botnet, **SYN Flood**, **ICMP Flood**, **Ping of Death**, studi kasus DDoS DNS 2016), **Packet Sniffing** (*Passive* vs *Active*, promiscuous mode), **IP Spoofing**, *On-path / DNS Spoofing*, *Replay Attack*, dan *Smurf Attack*.
  - Pembacaan langsung log paket **`tcpdump`** dan **`Wireshark`** untuk mendiagnosis serangan nyata (kasus DNS unreachable, brute-force redirect malware `yummyrecipesforme.com`, dan SYN flood Travel Agency) serta penyusunan *Incident Report* & *Risk Assessment Report*.
- **Security Hardening:**
  - **OS Hardening:** Patch/emergency patch, baseline image, least privilege, proteksi brute-force (*salting & hashing*, MFA/OTP, reCAPTCHA), physical hardening, dan isolasi uji via VM/Sandbox.
  - **Network Hardening:** *Defense in Depth* berlapis (**Firewall + IDS + IPS inline + Full Packet Capture + SIEM**), port filtering, maintenance rutin firewall & log.
  - **Cloud Hardening:** *Shared Responsibility Model*, IAM, **Security Groups**, **Hypervisor Type 1/2 & VM Escape**, flow logs & packet mirroring, **crypto-shredding**, serta manajemen kunci (**TPM, CloudHSM, FedRAMP**). Ditutup dengan portofolio analisis insiden ICMP DoS berbasis **NIST CSF**.

**Tools & Praktik Utama:**
- `ping`, `tcpdump` (analisis output CLI), Wireshark (analisis log TCP/HTTP), Firewall/NGFW/IDS/IPS, SIEM (Splunk & Chronicle), VPN (WireGuard/IPSec), VM/Sandbox, Hypervisor (ESXi/VirtualBox), TPM/CloudHSM, IPAddressGuide.

**Status:** Lengkap (4 modul, 18 file `.md` hingga penutup kursus).

---

### [`04-tools-of-the-trade-linux-and-sql`](./coursera/04-tools-of-the-trade-linux-and-sql/) — Course 4: Tools of the Trade: Linux and SQL

**Gambaran Besar:**
Transisi dari teori keamanan ke penguasaan perangkat teknis inti analis: sistem operasi, Linux, Bash shell, dan SQL. Catatan yang ada saat ini baru mencakup fondasi sistem operasi dan pengantar arsitektur Linux.

**Apa Saja yang Dipelajari (Sejauh Ini):**
- **Introduction to Operating Systems (Lengkap):** Peran OS sebagai jembatan *hardware*–*user*, klasifikasi OS (*closed-source*, *partially open-source*, *open-source*), keamanan OS & risiko **legacy OS / embedded software**, alur booting (**BIOS vs UEFI → Bootloader → OS**), *resource management* & Task Manager, virtualisasi (**VM, Sandbox, VM escape, KVM**), serta perbandingan **GUI vs CLI** (termasuk nilai forensik **history file** CLI).
- **The Linux Operating System (Baru Awal):** Peran Linux di cybersecurity (log review, IAM, distro forensik/pentest), sejarah Linux & **GNU Public License (GPL)**, serta **arsitektur Linux 6 lapis** (*User → Applications/Package Manager → Shell → Filesystem Hierarchy Standard (FHS) → Kernel/Drivers → Hardware*).

**Tools & Referensi Utama:**
- Task Manager, KVM, contoh perintah CLI `chmod`, Nano (konsep), serta buletin kerentanan OS (MSRC, Apple Security Updates, Ubuntu CVE Report, Google Cloud Security Bulletin).

**Catatan Kelengkapan:**
- **Sedang berjalan (In Progress):** Modul 01 selesai (5 file), Modul 02 baru 1 file pembuka; **Modul 03 (Bash Shell)** dan **Modul 04 (Databases & SQL)** belum dicatat.

---

## 3. Network

Folder [`network/`](./network/) berisi satu catatan mendalam khusus pengalamatan jaringan: [`ip4.md`](./network/ip4.md) (**Bab 11: IPv4 Addressing and Subnetting**, Sub-Bab 11.1–11.8 bergaya kurikulum CCNA/Cisco NetAcad).

**Gambaran Besar:**
Panduan konseptual dan matematis yang sangat terstruktur untuk menguasai pengalamatan IPv4 dari nol hingga perancangan subnet enterprise menggunakan **VLSM**, lengkap dengan konversi biner, tabel prefix, rumus siap ujian, dan studi kasus terhitung.

**Apa Saja yang Dipelajari:**
- **Struktur IPv4 & Logical AND (11.1):** Network vs Host portion (32-bit), Subnet Mask & Prefix Length (`/8` s.d. `/30`), operasi **Boolean AND** biner bit-per-bit untuk mencari *Network Address*, serta 4 tipe alamat dalam subnet (*Network, First Host, Last Host, Broadcast*).
- **Tipe Transmisi IPv4 (11.2):** Perbandingan **Unicast**, **Broadcast** (`255.255.255.255`, ARP/DHCP, dihentikan oleh router), dan **Multicast** (`224.0.0.0–239.255.255.255`).
- **Jenis Alamat IPv4 & Distribusi Global (11.3):** **Public vs Private IPv4 (RFC 1918)** & **NAT**, alamat khusus (**Loopback** `127.0.0.0/8` & **Link-Local/APIPA** `169.254.0.0/16`), sejarah **Classful Addressing** (Class A–E) menuju **CIDR**, serta hierarki distribusi **IANA → 5 RIR** (ARIN, LACNIC, RIPE NCC, AfriNIC, APNIC) → ISP.
- **Network Segmentation (11.4):** Konsep *Broadcast Domain* (Switch meneruskan vs Router membatasi), dampak *broadcast storm*, dan strategi segmentasi (berdasarkan lokasi, grup/departemen, dan jenis perangkat).
- **Teknik Subnetting (11.5–11.7):**
  - Subnetting pada *octet boundary* (`/8, /16, /24`) dan di dalam oktet (`/25`–`/30`, termasuk `/30` untuk link WAN point-to-point).
  - Subnetting lintas oktet untuk `/16` dan `/8` (aturan 2 bit host terakhir tak boleh dipinjam; skenario ≥100 subnet dari `/16` → `/23`, dan ≥1.000 subnet dari `/8` → `/18`).
  - Perancangan jaringan sesuai kebutuhan: pemisahan **Intranet (Privat + NAT)** vs **DMZ (Publik)** dan studi kasus alokasi ISP `172.16.0.0/22` ke subnet `/26`.
- **VLSM — Variable Length Subnet Mask (11.8):** Mengatasi pemborosan alamat pada FLSM dengan *subnetting a subnet* (urutkan kebutuhan dari terbesar ke terkecil, alokasi LAN `/27` + pemecahan sisa subnet menjadi WAN `/30` lengkap dengan pemetaan interface router).
- **Rumus Kunci Siap Ujian:** Jumlah subnet ($2^n$), host usable ($2^h - 2$), *block size* ($256 - \text{oktet mask}$), dan prosedur 5 langkah cepat.

---

## 4. English

Folder [`english/`](./english/) berisi 10 modul catatan terstruktur untuk **Fase 1 — Beginner (Level A1)** yang dirancang khusus dengan perbandingan Bahasa Indonesia dan *error analysis* kesalahan umum penutur Indonesia.

**Gambaran Besar:**
Membangun fondasi bahasa Inggris dari nol secara progresif—dimulai dari pelafalan dan kosakata esensial, lalu menyusun kerangka kalimat inti (positif, negatif, dan tanya) sebagai persiapan masuk ke Fase 2 (Elementary / sistem *tenses*).

**Apa Saja yang Dipelajari (`01`–`10`):**
- **Fonologi & Pelafalan (`01`):** Alfabet 26 huruf (IPA, US vs UK), sifat non-fonemis bahasa Inggris, *silent letters*, bunyi *th* (`/θ/` vs `/ð/`), *r* tanpa getaran, vokal pendek vs panjang (`ship/sheep`), dan bunyi *schwa* `/ə/`.
- **Angka, Hari, Bulan & Waktu (`02`):** *Cardinal* & *Ordinal numbers*, penekanan `-teen` vs `-ty`, nama hari & bulan, format tanggal US vs UK, serta cara membaca jam (*quarter/half past/to*, jebakan `12:00 AM` vs `12:00 PM`).
- **Personal Pronouns (`03`):** 5 bentuk kata ganti (*Subject, Object, Possessive Adjective, Possessive Pronoun, Reflexive*) dan perbedaannya dengan Bahasa Indonesia.
- **To Be — `am / is / are` (`04`):** Fungsi (identitas, sifat, lokasi, usia), *contractions*, kalimat positif/negatif/Yes-No/Wh-questions, serta jebakan menghilangkan atau menggandakan *to be* dengan verb aksi.
- **Vocabulary Dasar & Perkenalan (`05`–`06`):** Kosakata warna, benda rumah/kantor, keluarga, dan profesi (urutan *adjective + noun* & artikel profesi); sapaan berdasarkan waktu (*Good evening* vs *Good night*), menanyakan kabar, perkenalan diri/orang lain (formal vs informal), dan dialog utuh.
- **Demonstratives & Articles (`07`–`08`):** Matriks jarak × jumlah (`this, that, these, those`) sebagai pronoun/adjective; aturan **`a/an`** berdasarkan **bunyi awal** (bukan huruf), **`the`** (spesifik/unik/geografis), dan **zero article**.
- **Struktur Kalimat Inti & Keberadaan (`09`–`10`):** Pemisahan tegas jalur **to be** vs jalur **action verb (`do/does` + base verb)** untuk kalimat positif/negatif/tanya/Wh-questions; serta penggunaan **`There is / There are`** (*dummy subject*), penanda kuantitas (`some, any, many, much, a lot of`), dan perbedaannya dengan `It is / They are`.

---

## 5. Linux Labs

Folder [`linux-labs/`](./linux-labs/) saat ini **masih kosong** (`0` file dan belum ada subfolder catatan).

---

> **Catatan File Lain di Root:** Selain 5 folder materi belajar di atas, root repositori juga berisi [`README.md`](./README.md) (deskripsi singkat repositori) dan [`SKRIP-DEMO-PER-FITUR.md`](./SKRIP-DEMO-PER-FITUR.md) (skrip demo proyek terpisah di luar catatan belajar).
