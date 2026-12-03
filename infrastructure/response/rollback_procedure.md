# Rollback Procedure - RESP-001

Mode: REAL LAB ACTION
Action ID: RESP-001
Action: Temporary block of the test source on the pfSense LAN interface

## Scope
- Test source: Kali Linux VM, 192.168.10.20
- Test target: SOC-Ubuntu-SIEM VM, 192.168.20.10, TCP port 22
- Rule to remove: the pfSense LAN rule whose description is exactly "RESP-001". No other rule is touched.

## Before the action
- Baseline recorded in response_baseline.md (nc to 192.168.20.10 port 22 reports open).
- pfSense configuration backup downloaded (Diagnostics > Backup & Restore). The XML is kept outside the repository because it contains secrets.
- The rule matches only Kali -> 192.168.20.10 TCP/22, so Kali's access to the pfSense GUI (192.168.10.1) is not affected.

## Rollback steps
1. pfSense GUI (http://192.168.10.1): Firewall > Rules > LAN.
2. Delete the rule described "RESP-001" only.
3. Click Apply Changes.
4. Diagnostics > States > Reset States.
5. From Kali: nc -zv -w 3 192.168.20.10 22

## Success criteria
- nc reports port 22 open again.
- The LAN rule list matches the baseline screenshot (no RESP-001 rule).

## Do not
- Flush the whole firewall ruleset.
- Disable the firewall.
- Edit or delete the default LAN allow rule or the anti-lockout rule.

## Fallback if the GUI is unreachable
- pfSense console, option 15 (Restore recent configuration), or restore the saved XML backup under Diagnostics > Backup & Restore.

## Evidence to capture
- LAN rule list before the action, with the rule present, and after rollback.
- nc output before, during and after, each with a timestamp (date -Is).
