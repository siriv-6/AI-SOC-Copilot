# WEEK 4 — AI-SOC Copilot: Scenario Validation & Alert Pipeline Record

**Owner:** Joy  |  **Branch:** `joy-infrastructure`  |  **Environment:** isolated project lab (Wazuh Manager `SOC-Ubuntu-SIEM`)
**Test date:** 2026-09-19  |  **Mode:** controlled scenarios only, recommendation/simulation mode (no real infrastructure changed)

> **Time note:** The Wazuh dashboard displays IST (UTC+5:30). The alert's UTC timestamp is `2026-09-19T07:59:30.782Z`, which appears as `13:29:30.782` on the dashboard. Kali local time is EDT (UTC-4), so `03:58 EDT` = `07:58 UTC` = `13:28 IST`. The "5.5 hr offset" seen in the log is this display-timezone difference.

---

## 1. Lab Verification

| Component | Details | Status |
|---|---|---|
| SOC-Kali-Attacker | `10.0.2.6` | Verified |
| SOC-Ubuntu-Web | `10.0.2.5` (Apache/2.4.58, SSH 22, HTTP 80) | Verified |
| Wazuh agent (Ubuntu) | `soc-ubuntu-web`, ID `003` | Connected |
| Wazuh Manager | `SOC-Ubuntu-SIEM` | Running |

---

## 2. Scenario Mapping (`scenario_mapping.md` content)

| Scenario | Source | Target | Activity | Wazuh Alert | Rule | Severity |
|---|---|---|---|---|---|---|
| SC-01 | Kali (10.0.2.6) | Ubuntu (10.0.2.5) | Network discovery (nmap) | **None** | N/A | N/A |
| SC-02 | Kali (10.0.2.6) | Ubuntu (10.0.2.5) | Web reconnaissance (nikto) | **None** | N/A | N/A |
| SC-03 | Kali (10.0.2.6) | Ubuntu (10.0.2.5) | Failed SSH login (`soc-test`) | **Yes** | 5760 | 5 |

---

## 3. Scenario Details

### SC-01 — Network Reconnaissance

| Field | Value |
|---|---|
| Alert ID | N/A — no alert generated |
| Rule ID / Description / Severity | N/A |
| Agent | soc-ubuntu-web (target of the scan) |
| Test timestamp | Sep 19, 2026 03:58–03:59 EDT (Kali) ≈ 13:28–13:29 IST (dashboard) |
| Source IP | 10.0.2.6 (Kali) |
| Destination IP | 10.0.2.5 (soc-ubuntu-web) |
| Commands run | `nmap -sn 10.0.2.0/24` (5 live hosts found) and `nmap -sV 10.0.2.5` (port 22 SSH, port 80 HTTP) |
| Output files | `W4-SCENARIO-01.txt`, `W4-SCENARIO-01-services.txt` |
| Event data | No corresponding Wazuh alert found in the dashboard for this time window |

**Finding:** No alert was generated. The Wazuh agent is host-based (logs, file integrity) and does not inspect network traffic, so a ping sweep and service scan go undetected unless a network IDS (e.g., Suricata) or a dedicated port-scan rule is added. This is an expected detection gap and is documented as such.

### SC-02 — Web Reconnaissance

| Field | Value |
|---|---|
| Alert ID | N/A — no alert generated |
| Rule ID / Description / Severity | N/A |
| Agent | soc-ubuntu-web |
| Test timestamp | Sep 19, 2026 04:09:14–04:09:35 EDT (21 seconds) |
| Source IP | 10.0.2.6 (Kali) |
| Destination IP | 10.0.2.5 (soc-ubuntu-web), port 80 |
| Commands run | `curl -I http://10.0.2.5` (HTTP 200, Apache/2.4.58), then `nikto -h http://10.0.2.5 -output W4-SCENARIO-02.txt` |
| Scan summary | 8,102 requests, 0 errors, 4 items reported (missing X-Frame-Options, missing X-Content-Type-Options, no CGI directories, ETag inode disclosure — CVE-2003-1418) |
| Event data | No corresponding Wazuh alert found (dashboard refreshed and rechecked; total hits unchanged at 33) |

**Finding:** No alert was generated even with 8,102 requests. Possible cause to verify: the Apache access/error logs may not be monitored by the agent (check for a `<localfile>` entry for `/var/log/apache2/access.log` in the agent's `ossec.conf`). Until then SC-02 remains a documented detection gap.

### SC-03 — Controlled Failed SSH Login (detected)

| Field | Value |
|---|---|
| Alert ID | `1789804770.53592` (document `_id`: `iKmtuKABNNpoznFcgdT0`) |
| Rule ID | `5760` |
| Rule Description | sshd: authentication failed. |
| Severity (`rule.level`) | 5 |
| Rule groups | syslog, sshd, authentication_failed |
| Agent | soc-ubuntu-web (ID `003`, IP 10.0.2.5) |
| Manager | SOC-Ubuntu-SIEM |
| Timestamp | `2026-09-19T07:59:30.782+0000` (dashboard: Sep 19, 2026 @ 13:29:30.782 IST) |
| Source IP | 10.0.2.6 (Kali) |
| Destination | 10.0.2.5 (Ubuntu-web) — taken from `agent.ip`; the alert has no `data.dstip` field |
| Source port | 39008 |
| Target user | `soc-test` (dedicated project account) |
| Location / Decoder | `journald` / `sshd` |
| Full log | `Sep 19 07:59:28 soc-ubuntu-web sshd[2300]: Failed password for soc-test from 10.0.2.6 port 39008 ssh2` |
| Wazuh-native MITRE metadata | T1110.001 Password Guessing (Credential Access); T1021.004 SSH (Lateral Movement) |

**Related alert in the same window:** Rule `5503` "PAM: User login failed." (level 5) at 13:29:28.782 IST.

**Dashboard alert list (soc-ubuntu-web):**

| Timestamp (IST) | Rule ID | Level | Description |
|---|---|---|---|
| 13:29:30.782 | 5760 | 5 | sshd: authentication failed. |
| 13:29:28.782 | 5503 | 5 | PAM: User login failed. |
| 13:22:58.867 | 5553 | 4 | PAM misconfiguration. |
| 13:21:52.598 | 533 | 7 | Listened ports status (netstat) changed. |
| 13:21:48.646 | 503 | 3 | Wazuh agent started. |
| 13:21:27.907 | 506 | 3 | Wazuh agent stopped. |
| 13:21:24.088 | 5503 | 5 | PAM: User login failed. |

> The `mitre` block above is Wazuh's built-in rule metadata. It is kept in the original JSON unmodified, but the actual MITRE mapping for the AI-SOC pipeline is done by Arpith's MITRE agent.

---

## 4. Alert Field Validation (`alert_field_validation.md` content)

| Field | SC-01 | SC-02 | SC-03 |
|---|---|---|---|
| Timestamp | ✗ | ✗ | ✓ |
| Alert ID | ✗ | ✗ | ✓ |
| Rule ID | ✗ | ✗ | ✓ |
| Severity | ✗ | ✗ | ✓ |
| Agent | ✗ | ✗ | ✓ |
| Source | ✗ | ✗ | ✓ (`data.srcip`) |
| Destination | ✗ | ✗ | ✓* (`agent.ip`) |
| Event data | ✗ | ✗ | ✓ |

✗ = no Wazuh alert generated, so there is nothing to validate.
\* No `data.dstip` in the raw alert; destination is the agent's IP.

---

## 5. AI-SOC Input Preparation

The original Wazuh JSON is preserved unmodified at:

```
data/wazuh_alerts/FINAL-W4-TEST/original-wazuh-alert.json
```

Fields used from the real alert: `_source.timestamp`, `_source.rule.id` / `description` / `level` / `groups` / `mitre`, `_source.agent.id` / `name` / `ip`, `_source.data.srcip` / `dstuser` / `srcport`, `_source.decoder`, `_source.location`, `_source.full_log`.

**MITRE-ready information (SC-03):**

| Item | Value |
|---|---|
| Event type | Authentication failure (SSH) |
| Source | 10.0.2.6 (SOC-Kali-Attacker), port 39008 |
| Destination | 10.0.2.5 (SOC-Ubuntu-Web) |
| Rule | 5760 |
| Description | sshd: authentication failed. |
| Severity | 5 |
| Timestamp | 2026-09-19T07:59:30.782Z |
| Event data | user `soc-test`, `Failed password ... ssh2` |

---

## 6. Overall Status

| Stage | Result |
|---|---|
| Wazuh detection — SC-03 (failed SSH) | **PASS** — rule 5760, level 5, alert ID `1789804770.53592` |
| Wazuh detection — SC-01 (network recon) | **FAIL** — no alert (documented detection gap) |
| Wazuh detection — SC-02 (web recon) | **FAIL** — no alert (documented detection gap) |

---

## 7. Deliverable Checklist

| Item | Status |
|---|---|
| Wazuh Manager and Ubuntu agent verified | Done |
| SC-01, SC-02, SC-03 executed and monitored | Done |
| Original alert JSON preserved (SC-03) | Done |
| Alert field validation table | Done |
| MITRE-ready information (SC-03) | Done |
