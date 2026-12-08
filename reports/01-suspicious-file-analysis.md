# Task 1 Report: Static Analysis of `suspicious.txt` (Base64-Encoded Wiper Script)

## 1. Executive Summary
A suspicious file (`suspicious.txt`) containing a Base64-encoded payload was safely analyzed using **static analysis** (without execution) via both **CyberChef** (`From Base64`) and the **Kali Linux CLI** (`base64 -d`). Decoding revealed a destructive 3-line Bash wiper script designed to permanently delete all files from the root directory (`/*`), impacting system **Availability**.

## 2. Encoded Input vs. Decoded Output

**Original Base64 String (`samples/suspicious.txt`):**
```text
IyEvYmluL2Jhc2gKZWNobyAiSGFja2VkISBZb3VyIHN5c3RlbSBpcyBjb21wcm9taXNlZCIKcm0gLXJmIC8qCg==
```

**Decoded Output:**
```bash
#!/bin/bash
echo "Hacked! Your system is compromised"
rm -rf /*
```

![CyberChef Base64 Decoding Output](../screenshots/cyberchef-decoded.png)

## 3. Line-by-Line Technical Breakdown

| Line | Code | Technical Purpose | Security Impact |
| :--- | :--- | :--- | :--- |
| 1 | `#!/bin/bash` | **Shebang:** Instructs the OS to execute the script using the Bash interpreter. | Establishes script execution environment. |
| 2 | `echo "Hacked! Your system is compromised"` | Prints a taunting message to standard output. | Psychological intimidation / indicator of defacement or attack. |
| 3 | `rm -rf /*` | **Recursive Forced Deletion:** `rm` (remove), `-r` (recursive into all directories), `-f` (force without confirmation prompts), `/*` (all files/folders under root `/`). | **Critical (Availability):** Acts as a destructive wiper; if executed with `root`/`sudo` privileges, it destroys the OS and all accessible data. |

## 4. Security Analysis Questions

1. **What do you observe after decoding the script?**
   The seemingly harmless Base64 string decodes into a 3-line Linux Bash script that prints a compromise message and immediately attempts to wipe the entire filesystem.
2. **Is the script harmful? Why or why not?**
   **Yes, it is highly destructive.** While line 2 is harmless text, line 3 (`rm -rf /*`) forcibly and recursively deletes every file and directory the executing user has permission to remove. Running it as `root` (or via `sudo`) renders the system unbootable and causes catastrophic data loss (a direct attack on the **Availability** pillar of the CIA Triad).
3. **Why would an attacker encode this script in Base64?**
   - **Obfuscation:** Hides obvious malicious keywords like `rm -rf /*` from human inspection.
   - **Basic Filter Evasion:** Bypasses simple signature-based email gateways or naive text filters that only scan for plaintext commands.
   - **Safe Transport:** Ensures special characters (quotes, newlines, slashes) survive intact across emails, web forms, or command-line arguments.

## 5. Recommended Mitigations
- **Least Privilege:** Never run unknown scripts as `root` or with `sudo`.
- **Static Inspection:** Always inspect and decode untrusted files in an isolated environment or CyberChef before execution.
- **Email & Endpoint Filtering:** Use modern EDR and email security gateways capable of recursively decoding Base64 attachments and flagging destructive command patterns.
- **Immutable Backups:** Maintain offline/immutable backups to recover rapidly from wiper attacks.
