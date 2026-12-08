# Task 3 Report: Malware Detection Verification (EICAR Test File & VirusTotal)

## 1. Executive Summary
To safely validate signature-based malware detection without handling live malicious payloads, the industry-standard 68-byte **EICAR Anti-Malware Test File** was generated inside an isolated Kali Linux VM, verified via its **SHA-256 cryptographic hash**, and submitted to **VirusTotal**. Out of 67 active security engines, **65 / 67** flagged the file as `virus.eicar/test`.

## 2. File Metadata & Indicator of Compromise (IoC)

| Attribute | Value |
| :--- | :--- |
| **Filename** | `eicar.com.txt` |
| **File Size** | `68 bytes` |
| **SHA-256 Hash** | `275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f` |
| **VirusTotal Detection Ratio** | **65 / 67** security vendors flagged |
| **Popular Threat Label** | `virus.eicar/test` |

![VirusTotal EICAR Detection Summary](../screenshots/virustotal-eicar.jpg)

## 3. Analysis Questions

1. **How many antivirus engines flagged the file as malicious?**
   **65 out of 67** security vendors on VirusTotal flagged the EICAR test file (including Microsoft, Kaspersky, BitDefender, Sophos, Malwarebytes, Avast, and ESET).
2. **Why is the EICAR file considered safe, yet detected as a threat?**
   - The EICAR file contains **zero malicious code** — it is a harmless 68-character ASCII string that only prints a test message if executed in legacy DOS.
   - Antivirus vendors intentionally include the exact EICAR string and its hash in their **signature databases** so security teams, SOC analysts, and system administrators can safely verify that endpoint protection, email gateways, and SIEM alerts are functioning properly without risking a real malware outbreak.

## 4. SOC Analyst Application
In real-world incident response, analysts never rely on filenames (which attackers easily change). Instead, they compute the **SHA-256 hash** (an immutable **Indicator of Compromise / IoC**) and query threat intelligence platforms like **VirusTotal** to check multi-vendor consensus without even needing to upload sensitive internal files.
