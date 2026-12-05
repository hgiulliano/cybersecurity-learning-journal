# 📌 Resources & Analyst Toolkit

Quick-lookup links, cheat sheets, and reference tools used during home lab sessions and alert investigations.

---

## 🧰 Triage & Enrichment Toolkit

| Category | Tool | What I Use It For |
| :--- | :--- | :--- |
| **IOC Reputation** | [VirusTotal](https://www.virustotal.com/) | File hash, domain, and URL reputation checks |
| **IP Intelligence** | [AbuseIPDB](https://www.abuseipdb.com/) | Checking if a source IP has prior brute-force or scan reports |
| **Data Decoding** | [CyberChef](https://gchq.github.io/CyberChef/) | Decoding Base64, hex, URL-encoded payloads, and regex extraction |
| **Attack Mapping** | [MITRE ATT&CK](https://attack.mitre.org/) | Mapping observed host/network behavior to Tactics & Techniques |
| **Linux Binaries** | [GTFOBins](https://gtfobins.github.io/) | Checking how standard Unix binaries can be abused for privilege escalation |
| **Windows Binaries** | [LOLBAS](https://lolbas-project.github.io/) | Identifying native Windows binaries used in living-off-the-land attacks |
| **LLM Security** | [OWASP LLM Top 10](https://genai.owasp.org/) | Reference taxonomy for prompt injection and agentic security risks |

---

## 📂 Planned Reference Files

- `ports.md` — Common TCP/UDP ports, legitimate services, and typical abuse patterns.
- `commands.md` — High-frequency CLI one-liners for `tcpdump`, `nmap`, `ss`, `grep`, and `journalctl`.
- `wireshark-filters.md` — Display filters for ARP, DNS, HTTP, SYN scans, and TCP stream reconstruction.
