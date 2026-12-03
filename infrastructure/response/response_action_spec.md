# Response Action Specification

Action ID: RESP-001
Action: Temporary block of dedicated test source
Target: Kali test source 192.168.10.20 to SIEM SSH service 192.168.20.10, TCP port 22
Prerequisites: Confirmed pfSense GUI access, baseline recorded, rollback procedure written and configuration backup downloaded
Approval required: Yes
Expected effect: Kali cannot reach 192.168.20.10 on TCP port 22; other traffic and the pfSense GUI are unaffected
Verification: From Kali, nc -zv -w 3 192.168.20.10 22 fails while the rule is active and succeeds after rollback
Rollback: Delete the LAN rule described "RESP-001", apply changes, reset states (see rollback_procedure.md)
Audit evidence: Rule list screenshots, rule change timestamp, nc output with timestamps
Mode: REAL LAB ACTION

## Rule definition (pfSense, Firewall > Rules > LAN, placed at the top)
- Action: Block
- Interface: LAN
- Protocol: TCP
- Source: 192.168.10.20
- Destination: 192.168.20.10, port 22
- Description: RESP-001
