# AI Network Scanner

An automated network vulnerability assessment tool that combines **nmap** service detection with **nikto** web vulnerability scanning, generating clean markdown reports.

## Features

- **Nmap Service Scan** - Detects open ports and service versions (`nmap -sV`)
- **Nikto Web Scan** - Automatically runs nikto when ports 80/443 are detected open
- **Markdown Reports** - Clean, structured reports saved to `reports/report.md`
- **Terminal Summary** - Quick overview printed after scan completion
- **Auto-detection** - Automatically skips nikto if no web ports are found

## Requirements

- Python 3.7+
- [Nmap](https://nmap.org/) installed and in PATH
- [Nikto](https://cirt.net/Nikto2) installed and in PATH (for web scanning)

### Installing Requirements

**Linux (Kali/Debian):**
```bash
sudo apt update
sudo apt install nmap nikto
```

**macOS:**
```bash
brew install nmap nikto
```

**Windows:**
- Download nmap from https://nmap.org/download.html
- Nikto requires Perl; use WSL or install Strawberry Perl

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/ai-network-scanner.git
cd ai-network-scanner
```

## Usage

**Basic scan:**
```bash
python scanner.py scanme.nmap.org
```

**Interactive mode:**
```bash
python scanner.py
# Prompts for target input
```

**Scan a local IP:**
```bash
python scanner.py 192.168.1.1
```

## Example Output

### Terminal Summary

```
============================================================
  AI Network Scanner
  Automated Nmap + Nikto Vulnerability Assessment
============================================================

[*] Target: scanme.nmap.org

[*] Running nmap -sV on scanme.nmap.org...
[*] Running nikto on scanme.nmap.org:80...
[+] Report saved to reports/report.md

--------------------------------------------------
  SCAN SUMMARY
--------------------------------------------------
  Target:     scanme.nmap.org
  Open Ports: 5

  Ports Found:
    - 22/tcp: ssh (OpenSSH 6.6.1p1 Ubuntu 2ubuntu2)
    - 80/tcp: http (Apache httpd 2.4.7)
    - 9929/tcp: ssh (OpenSSH 6.6.1p1 Ubuntu 2ubuntu2)
    - 31337/tcp: tcpwrapped
    - 54313/tcp: ssh (OpenSSH 6.6.1p1 Ubuntu 2ubuntu2)

  Web Ports:  80
  Nikto Run:  Yes
--------------------------------------------------
```

### Generated Report (reports/report.md)

```markdown
# Network Scan Report

**Target:** scanme.nmap.org
**Scan Date:** 2026-05-31 14:30:00
**Scanner:** AI Network Scanner (nmap + nikto)

---

## Nmap Service Scan

Starting Nmap 7.94 ( https://nmap.org ) at 2026-05-31 14:30 UTC
Nmap scan report for scanme.nmap.org (45.33.32.156)
Host is up (0.051s latency).
Not shown: 996 closed ports
PORT      STATE SERVICE     VERSION
22/tcp    open  ssh         OpenSSH 6.6.1p1 Ubuntu 2ubuntu2 (Ubuntu Linux; protocol 2.0)
80/tcp    open  http        Apache httpd 2.4.7 ((Ubuntu))
9929/tcp  open  ssh         OpenSSH 6.6.1p1 Ubuntu 2ubuntu2 (Ubuntu Linux; protocol 2.0)
31337/tcp open  tcpwrapped
54313/tcp open  ssh         OpenSSH 6.6.1p1 Ubuntu 2ubuntu2 (Ubuntu Linux; protocol 2.0)
Service detection performed. Please report any incorrect results.
Nmap done: 1 IP address (1 host up) scanned in 11.72 seconds

### Open Ports Summary

| Port | Service | Version |
|------|---------|---------|
| 22/tcp | ssh | OpenSSH 6.6.1p1 Ubuntu 2ubuntu2 |
| 80/tcp | http | Apache httpd 2.4.7 |
| 9929/tcp | ssh | OpenSSH 6.6.1p1 Ubuntu 2ubuntu2 |
| 31337/tcp | tcpwrapped | N/A |
| 54313/tcp | ssh | OpenSSH 6.6.1p1 Ubuntu 2ubuntu2 |

---

## Nikto Web Scan

Ports 80/443 were detected open. Running nikto scan:

- Nikto v2.1.6
---------------------------------------------------------------------------
+ Target IP:        45.33.32.156
+ Target Hostname:  scanme.nmap.org
+ Target Port:      80
+ Start Time:       2026-05-31 14:30:15
---------------------------------------------------------------------------
+ Server: Apache/2.2.7 (Ubuntu)
+ OSVDB-3092: This might be interesting... potentially interesting directory: /nmap/
+ OSVDB-3092: This might be interesting... potentially interesting directory: /usage/
---------------------------------------------------------------------------
+ 1 host(s) tested
---------------------------------------------------------------------------
```

## Report Output

Reports are saved to `reports/report.md` with:
- Nmap raw output
- Parsed port/service table
- Nikto results (when applicable)
- Timestamp and metadata

## License

MIT

## Disclaimer

This tool is for authorized security testing only. Always obtain permission before scanning targets you don't own.
