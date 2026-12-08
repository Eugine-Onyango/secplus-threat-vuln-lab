# CompTIA Security+ Lab: Threat Analysis, Vulnerability Discovery & Malware Detection

A hands-on, end-to-end cybersecurity lab demonstrating practical **static payload analysis**, **network and web vulnerability discovery**, and **signature-based malware detection** aligned with CompTIA Security+ (SY0-701) Domain 2 (*Threats, Vulnerabilities, and Mitigations*).

---

## Lab Architecture & Environment

| Component | Details | Role |
| :--- | :--- | :--- |
| **Analyst / Scanner VM** | Kali Linux 2025.3 (VirtualBox) | Static decoding (`base64`), Nmap, Nikto, isolated EICAR handling |
| **Target Host** | Windows Host (`192.168.1.112`) | Local XAMPP 8.3.37 (Apache `2.4.71`, OpenSSL `3.5.9`, PHP `8.3.37`) |
| **External Tools** | CyberChef (GCHQ), VirusTotal | Safe browser-based Base64 decoding & multi-engine hash/file scanning |

---

## Repository Structure

```text
secplus-threat-vuln-lab/
├── README.md
├── .gitignore
├── samples/
│   └── suspicious.txt                          # Base64-encoded sample (static analysis only)
├── reports/
│   ├── 01-suspicious-file-analysis.md          # Task 1: Base64 wiper forensic breakdown
│   ├── 02-nmap-nikto-vulnerability-report.md   # Task 2: Nmap & Nikto findings + mitigations
│   └── 03-eicar-virustotal-report.md           # Task 3: EICAR hash & VirusTotal analysis
└── screenshots/
    ├── cyberchef-decoded.png
    ├── nmap-scan.jpg
    ├── nikto-scan.jpg
    ├── virustotal-eicar.jpg
    └── virustotal-eicar-vendors.jpg
```

---

## Task 1: Static Analysis of `suspicious.txt` (CyberChef & Linux CLI)

- **Objective:** Safely decode and analyze an obfuscated Base64 payload without executing it.
- **Tools Used:** CyberChef (`From Base64`) and Kali Linux terminal (`base64 -d`).
- **Key Finding:** The Base64 string decoded into a destructive 3-line Bash wiper script (`rm -rf /*`) designed to cause total **Availability** loss if executed with elevated privileges. Attackers use Base64 for **obfuscation** to evade naive text filters and casual human inspection.
- **Full Report:** [reports/01-suspicious-file-analysis.md](reports/01-suspicious-file-analysis.md)

![CyberChef Base64 Decoding](screenshots/cyberchef-decoded.png)

---

## Task 2: Vulnerability Discovery with Nmap & Nikto

- **Objective:** Map the attack surface of a local XAMPP Apache web server from Kali Linux and translate findings into enterprise mitigations.
- **Nmap Scan (`sudo nmap -sV -O 192.168.1.112`):** Discovered 6 open TCP ports (`80`, `135`, `139`, `443`, `445`, `8080`) and fingerprinted **Microsoft Windows** running **Apache httpd 2.4.71 / PHP 8.3.37**.
- **Nikto Scan (`nikto -h http://192.168.1.112`):** Executed 8,010 HTTP requests and reported **21 findings**, including:
  - Active `HTTP TRACE` method (Cross-Site Tracing / XST risk)
  - Missing security headers (`CSP`, `HSTS`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`)
  - Exposed `/server-status`, `/server-info`, and `/phpmyadmin/` endpoints
  - Directory indexing enabled on `/img/` and `/icons/` (CWE-548)
  - Server version banner disclosure (`Apache/2.4.71`, `PHP/8.3.37`)
- **Full Report & Mitigation Matrix:** [reports/02-nmap-nikto-vulnerability-report.md](reports/02-nmap-nikto-vulnerability-report.md)

![Nmap Port and OS Scan](screenshots/nmap-scan.jpg)
![Nikto Web Vulnerability Scan](screenshots/nikto-scan.jpg)

---

## Task 3: Malware Detection Verification (EICAR + VirusTotal)

- **Objective:** Safely test signature-based antivirus detection and Indicators of Compromise (IoCs) using the harmless 68-byte EICAR test string inside Kali Linux.
- **Verified SHA-256 Hash:** `275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f`
- **VirusTotal Result:** **65 / 67** security vendors flagged the file as `virus.eicar/test`.
- **Key Takeaway:** EICAR contains zero malicious code, yet triggers AV alarms because vendors intentionally include its signature to let security teams safely validate endpoint protection and SOC alerting pipelines.
- **Full Report:** [reports/03-eicar-virustotal-report.md](reports/03-eicar-virustotal-report.md)

![VirusTotal EICAR Detection](screenshots/virustotal-eicar.jpg)

---

## Core Security+ Concepts Demonstrated
- **Threat Actors & Social Engineering:** Phishing, pretexting, urgency/authority delivery vectors.
- **Static Analysis & Obfuscation:** Inspecting encoded payloads safely without execution.
- **Attack Surface Management & Hardening:** Port discovery, disabling `HTTP TRACE`, restricting admin interfaces, configuring security headers, and hiding version banners.
- **Threat Intelligence & IoCs:** Cryptographic hashing (`SHA-256`), signature-based detection, and multi-engine validation via VirusTotal.
