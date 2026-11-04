# Manual Response Test

Action ID: RESP-001
Test source: Kali, 192.168.10.20
Test target: SOC-Ubuntu-SIEM, 192.168.20.10, TCP port 22
Initial state: Baseline recorded (ping replies, nc reports port 22 open). See response_baseline.md.
Action performed: <fill in after test: pfSense LAN block rule RESP-001 added, applied, states reset, with timestamp>
Expected result: nc -zv -w 3 192.168.20.10 22 from Kali fails while the rule is active
Actual result: <fill in after test>
Verification method: nc -zv -w 3 192.168.20.10 22 from Kali, with date -Is, screenshot attached
Rollback performed: <fill in after test: rule deleted, applied, states reset, with timestamp>
Restored state: <fill in after test: nc reports port 22 open again>
Errors: <fill in after test, or "None">
Mode: REAL LAB ACTION
Final status: PENDING (change to PASS or FAIL only after the test has been run)

## Related alert
- Failed SSH logins for soc-test generated from Kali before the action
- Wazuh alert ID: <fill in>
- Rule ID: <fill in>
- Level: <fill in>
- Timestamp: <fill in>
