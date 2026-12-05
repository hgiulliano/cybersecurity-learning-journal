# 📚 Fundamentals — Defensive Note-Taking Standard

Notes in this directory follow a **detection-oriented format**. Instead of summarizing textbook definitions, every topic is documented around how a system behaves normally versus how it looks when abused.

---

## 📝 Standard Note Structure

Every markdown file inside `networking/`, `linux/`, or `windows/` follows this five-part template:

1. **Core Mechanism:** How the protocol, service, or OS feature works under the hood (ports, handshakes, daemons, or registry/config paths).
2. **Normal Baseline:** What expected activity looks like in a healthy environment (to help filter out False Positives).
3. **Abuse & Attack Vectors:** How attackers misuse the feature (e.g., DNS tunneling, cron persistence, ARP spoofing, credential dumping).
4. **Telemetry & Log Artifacts:** Exact locations and identifiers where activity is recorded:
   - **Network:** Wireshark display filters and packet flags.
   - **Linux:** Log files (`/var/log/auth.log`, `syslog`, `journalctl`) and process trees.
   - **Windows:** Event IDs (Security, System, Sysmon).
5. **Quick Verification Commands:** CLI one-liners to inspect state, active connections, or recent changes during an investigation.

---

## 📁 Directory Layout

- **`networking/`** — OSI/TCP-IP layers, subnetting, ARP, DNS, HTTP/S, SMB, and SSH mechanics.
- **`linux/`** — Permissions, user/group management, `systemd`, background processes, and log parsing.
- **`windows/`** — Active Directory fundamentals, Windows Event Logs, Sysmon telemetry, and PowerShell basics.
