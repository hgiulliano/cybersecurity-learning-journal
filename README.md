<h1 align="center">
🛡️ Cybersecurity Learning Journal
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active%20Study-green?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/Focus-SOC%20Tier%201-blue?style=for-the-badge" alt="Focus">
</p>

<p align="center">
A public study repository documenting my studies in defensive cybersecurity, from networking fundamentals to hands-on labs and alert triage write-ups, on my path to becoming a SOC Analyst. I study the theory first, and the labs come next.
</p>

---

## 📚 Study Philosophy
I write my notes, summaries, and investigation reports **in my own words**, after studying. I use AI as a study partner to explain technical concepts, double-check my understanding, and review my English phrasing, and I avoid auto-generating study notes so I can build real understanding about the topics I'm studying.

---

## 🎯 Focus Areas

- **Networking & Packet Analysis** *(in progress)*: OSI and TCP/IP, then TCP handshakes, ARP, DNS, and reconnaissance signatures, with Wireshark and Nmap later on.
- **Linux & Windows Internals** *(planned)*: Understanding file systems, permissions, systemd services, authentication logs (`/var/log`), and Windows Event Logs.
- **SIEM & Detection Engineering** *(planned)*: Building a local Wazuh home lab to simulate attacks, read raw telemetry, and map behaviors to **MITRE ATT&CK**.
- **Alert Triage Workflows** *(planned)*: Practicing structured investigations (True Positive vs. False Positive) on blue-team platforms like TryHackMe and LetsDefend.
- **AI & LLM Security** *(planned)*: Studying prompt injection mechanics, OWASP Top 10 for LLMs, and security boundaries in agentic workflows.

---

## 📈 Progress

| Area | Note | Status |
|------|------|--------|
| Networking | [OSI model and the 7 layers](fundamentals/networking/01-osi-model-and-7-layers.md) | Done |
| Networking | TCP/IP model and encapsulation | Planned |

More notes are listed in each folder's README.

---

## 🛠️ Tools

### **Using now**
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-0DB7ED?style=for-the-badge&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white)

### **Learning next**
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)

---

## 📂 Repository Structure

```text
├── fundamentals/      # Core theory notes on networking, Linux, and Windows
│   └── networking/    # Numbered notes, one per topic
├── soc/               # Home lab setups (Wazuh), pcap analyses, and triage write-ups
├── ai-security/       # Study notes on LLM vulnerabilities and prompt injection
├── resources/         # Quick-reference cheat sheets (ports, CLI commands, glossary)
├── LICENSE            # MIT License
└── README.md
```

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

<div align="center">

Made by [@hgiulliano](https://github.com/hgiulliano)

</div>
