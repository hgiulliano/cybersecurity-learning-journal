# 🛡️ SOC Operations — Triage Playbook & Write-up Standard

This directory contains home lab configurations (`homelab/`), packet capture analyses (`traffic/`), and alert investigations (`writeups/`). Every investigation follows a repeatable **Tier 1 triage workflow**.

---

## 🔍 Tier 1 Alert Triage Checklist

### 1. Intake & Initial Context
- [ ] **Rule & Severity:** What triggered the alert (Wazuh rule ID, SIEM correlation, or IDS signature)?
- [ ] **Timestamp & Timeline:** When did the event start, how long did it last, and is it still active?
- [ ] **Asset Criticality:** Is the target a workstation, an internal server, or an internet-facing service?

### 2. Artifact & IOC Extraction
- [ ] **Network:** Source IP, Destination IP, ports, protocol, User-Agent, DNS queries, or URLs.
- [ ] **Host:** Hostname, user account, parent/child process chain (`PPID` -> `PID`), command-line arguments, and file hashes (SHA256).

### 3. Enrichment & Reputation Check
- [ ] **External IPs / Domains / Hashes:** Check reputation, ASN, geolocation, and passive DNS (VirusTotal, AbuseIPDB, Shodan).
- [ ] **Internal Context:** Verify if the source IP belongs to an authorized vulnerability scanner, admin jump host, or scheduled backup job.

### 4. Scope & Lateral Movement Check
- [ ] Did the source IP interact with other internal hosts?
- [ ] Were new users created, privileges escalated (`sudo`, `su`, admin group), or persistence mechanisms added (`crontab`, `systemd`, scheduled tasks)?

### 5. Verdict & Reporting
- [ ] **MITRE ATT&CK Mapping:** Map observed behavior to Tactic and Technique ID (e.g., `T1046 - Network Service Discovery`).
- [ ] **Classification:** **True Positive** (confirmed malicious/unauthorized), **Benign True Positive** (authorized test/admin activity), or **False Positive** (misconfigured rule/noise).
- [ ] **Recommended Action:** Immediate containment steps (block IP, isolate host, revoke credentials) and detection tuning notes.

---

## 📄 Write-up File Format (`writeups/` & `traffic/`)

Each investigation report is saved as `YYYY-MM-DD-short-title.md` with:
- **Alert Summary** (Source, Target, Rule/PCAP overview)
- **Investigation Timeline & Evidence** (Filtered logs, Wireshark screenshots, or CLI outputs)
- **MITRE ATT&CK Mapping**
- **Final Verdict & Lessons Learned**
