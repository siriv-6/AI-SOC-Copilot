# Week 3 — Wazuh Detection & Alert Validation

**Validated by:** Joy
**Wazuh Manager:** SOC-Ubuntu-SIEM
**Lab network:** 192.168.10.0/24
**Attacker:** SOC-Kali-Attacker (192.168.10.30)
**Targets:** SOC-Ubuntu-Web (192.168.10.10), SOC-Windows10
**Date:** 2026-09-02

## Validation Table

| Test ID  | Activity          | Detected | Alert ID                    | Rule ID                  | Severity          |
|----------|-------------------|----------|-----------------------------|--------------------------|-------------------|
| TEST-001 | Network Discovery | NO       | N/A                         | N/A                      | N/A               |
| TEST-002 | Service Scan      | NO       | N/A                         | N/A                      | N/A               |
| TEST-003 | Web Scan          | NO       | N/A                         | N/A                      | N/A               |
| TEST-004 | Failed SSH        | YES      | 1788372485.314794 (rule 2502) | 5503, 5760, 2502       | Level 5 → Level 10 |
| TEST-005 | Windows Event     | PENDING  | PENDING                     | PENDING                  | PENDING           |

---

## TEST-001 — Network Discovery

- **Activity:** `nmap -sn 192.168.10.0/24`
- **Source:** SOC-Kali-Attacker (192.168.10.30)
- **Timestamp:** 2026-09-02 09:52 UTC
- **Detected:** NO
- **Alert ID / Rule ID / Severity:** N/A
- **Possible reason:** Wazuh is host-based (agent logs, files, processes). It is not a network IDS, so it cannot see raw ICMP/ARP traffic from Kali unless a network IDS such as Suricata is integrated.
- **Verification:** Full-file grep for source IP `192.168.10.30` across `alerts.json` returned zero matches. Dashboard filter `data.srcip` showed only `192.168.10.30` and `127.0.0.1` as available values.

## TEST-002 — Service Discovery

- **Activity:** `nmap -sV 192.168.10.10`
- **Source:** SOC-Kali-Attacker
- **Detected:** NO
- **Alert ID / Rule ID / Severity:** N/A
- **Possible reason:** The Ubuntu `auth.log` logged the connection ("Connection closed by 192.168.10.30 port 36204" at 17:29:55 UTC), but no Wazuh rule fired. The `-sV` banner grab only connects and disconnects without attempting authentication. Default Wazuh SSH rules trigger on authentication events (failed/accepted password, invalid user), not on generic connection-close messages.

## TEST-003 — Web Server Scan

- **Activity:** `nikto -h http://192.168.10.10`
- **Source:** SOC-Kali-Attacker
- **Timestamp:** 2026-09-02 17:52:42 – 17:54:11 UTC (23:22:42 – 23:24:11 IST)
- **Detected:** NO
- **Alert ID / Rule ID / Severity:** N/A
- **Nikto findings:** Apache/2.4.58; missing X-Frame-Options and X-Content-Type-Options headers; ETag inode leak (CVE-2003-1418); 8074 requests, 4 items reported.
- **Possible reason:** No active log collection or rule set is configured for Apache access/error logs on this agent, so Wazuh has no visibility into HTTP scanning activity.
- **Verification:** The dashboard shows no HTTP-related alerts in the scan window (23:22–23:24 IST). Only unrelated events appeared (dpkg rules 2902/2904, PAM 5501/5502, sudo 5402, netstat change 533).

## TEST-004 — Controlled Failed SSH Login

- **Activity:** 3 intentionally failed SSH logins as `soc-test` from Kali
- **Target agent:** soc-ubuntu-web
- **Ubuntu log event:** YES
- **Detected:** YES
- **Primary Rule IDs:** 5760 (sshd: authentication failed), escalating to 2502 (repeated failure)
- **Severity:** Level 5 for individual failures, Level 10 for the repeated-failure pattern

| Time (IST) | Time (UTC) | Rule ID | Level | Description                                   |
|------------|------------|---------|-------|-----------------------------------------------|
| 23:37:47   | 18:07:47   | 5503    | 5     | PAM: User login failed                        |
| 23:37:49   | 18:07:49   | 5760    | 5     | sshd: authentication failed                   |
| 23:37:59   | 18:07:59   | 5760    | 5     | sshd: authentication failed                   |
| 23:38:03   | 18:08:03   | 5760    | 5     | sshd: authentication failed                   |
| 23:38:05   | 18:08:05   | 2502    | 10    | syslog: User missed the password more than one time |

Context events from the same session: account creation (rules 5902, 5901, 5904, 5555 at 23:32–23:33 IST) and a successful SSH login (rule 5715 at 23:36:01 IST).

**Alert ID (selected for AI-SOC):** `1788372485.314794` (rule 2502, level 10, srcip 192.168.10.30, user soc-test, MITRE T1110 Brute Force). Saved at `data/wazuh_alerts/TEST-004/wazuh-alert.json`.

## TEST-005 — Windows Event

- **Activity:** `Restart-Service Spooler` on SOC-Windows10
- **Status:** PENDING. No Windows agent alert is shown in the collected output yet.
- **To complete:** Run `sudo /var/ossec/bin/agent_control -l` to confirm SOC-Windows10 is connected, then check the Wazuh dashboard / `alerts.json` for the Spooler event. If nothing appears, record `Detected: NO` with a reason (agent disconnected / rule did not match / event not collected). Do not fabricate an alert.

---

## Environment Checks

- `wazuh-manager`, `wazuh-indexer` and `wazuh-dashboard` were started on SOC-Ubuntu-SIEM and `ossec.log` was monitored (indexer connector initialized successfully).
- `soc-ubuntu-web` (agent 003) is connected. Its agent stop/start events (rules 506/503) were visible in `alerts.json`.

## Notes

- Alerts from `soc-ubuntu-web` show agent IP `10.0.3.15`, while the lab network is 192.168.10.0/24. Confirm which interface the agent registered with.
- Wazuh is host-based. TEST-001, 002 and 003 are network-level activities, so the NO results are expected for this setup, not a failure of the agent. Enabling Apache log collection (TEST-003) or integrating Suricata (TEST-001/002) would let these be detected.
