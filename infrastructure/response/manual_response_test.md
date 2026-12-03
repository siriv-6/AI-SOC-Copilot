# Manual Response Test

Action ID: RESP-001
Test source: Kali, 192.168.10.20
Test target: SOC-Ubuntu-SIEM, 192.168.20.10, TCP port 22
Initial state: At 2026-11-04T09:44:48 UTC ping to 192.168.20.10 got 3/3 replies (ttl=63) and nc -zv -w 3 192.168.20.10 22 reported "(ssh) open". LAN rules: anti-lockout, default allow LAN to any (IPv4 and IPv6), no RESP-001 rule. (evidence_05, evidence_06)
Action performed: pfSense LAN rule added: Block, IPv4, TCP, source 192.168.10.20, destination 192.168.20.10 port 22, logging on, description RESP-001. Applied, then Diagnostics > States > Reset States. Rule created at about 09:49:20 UTC (pfSense rule tracker ID 1793785760 is a Unix timestamp). (evidence_07, evidence_09)
Expected result: nc -zv -w 3 192.168.20.10 22 fails while the rule is active
Actual result: At 2026-11-04T09:50:31 UTC nc reported "22 (ssh) : Connection timed out". The pfSense firewall log shows RESP-001 blocking TCP:S from 192.168.10.20 to 192.168.20.10:22 at 09:50:35, 09:50:36 and 09:50:37 UTC. (evidence_08, evidence_10)
Verification method: nc -zv -w 3 192.168.20.10 22 from Kali with date -Is in the same command; pfSense firewall log entries for rule RESP-001. The pfSense GUI at http://192.168.10.1 stayed reachable from Kali while the rule was active (rules and log pages loaded in evidence_09 and evidence_10), so the rule is limited to SSH to the SIEM.
Rollback performed: RESP-001 deleted from the LAN rules (evidence_11), changes applied and states reset per rollback_procedure.md. Exact deletion time not captured; it occurred between 09:50:37 and 09:59:09 UTC.
Restored state: At 2026-11-04T09:59:09 UTC nc reported "22 (ssh) open". Original connectivity restored. (evidence_12)
Errors: None affecting the result. Earlier mistyped commands (not part of the test) were corrected.
Mode: REAL LAB ACTION
Final status: PASS

## Related alert (incident that motivated the response)
- Trigger: three failed SSH logins for soc-test from 192.168.10.20 at 09:11:16, 09:11:22 and 09:11:29 UTC (evidence_01, evidence_02)
- Wazuh rule 5760, level 5, "sshd: authentication failed" (two alerts, 09:11:23 and 09:11:29 UTC)
- Wazuh rule 2502, level 10, "syslog: User missed the password more than one time", MITRE T1110 Brute Force
- Alert ID: 1793783491.50400
- Alert timestamp: 2026-11-04T09:11:31.933 UTC
- Agent: 000 (SOC-Ubuntu-SIEM, local logs)
- Evidence: evidence_03, evidence_04

## Evidence index (folder: evidence/)
- [x] evidence_01_kali_ssh_failed_logins.png
- [x] evidence_02_siem_auth_log_failed_password.png
- [x] evidence_03_wazuh_alerts_5760_5760_2502.png
- [x] evidence_04_wazuh_alert_2502_detail.png
- [x] evidence_05_baseline_ping_nc_open.png
- [x] evidence_06_lan_rules_before.png
- [x] evidence_07_lan_rules_resp001_applied.png
- [x] evidence_08_nc_timed_out_block_active.png
- [x] evidence_09_lan_rules_resp001_active.png
- [x] evidence_10_firewall_log_resp001_blocks.png
- [x] evidence_11_lan_rules_after_delete.png
- [x] evidence_12_nc_open_after_rollback.png
- [ ] Wazuh dashboard view of the rule 2502 alert (not yet captured)
