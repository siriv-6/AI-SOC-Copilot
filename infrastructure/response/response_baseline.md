# Response Baseline

Mode: REAL LAB ACTION
Action ID: RESP-001
Baseline timestamp: 2026-11-04T04:44:48-05:00 (09:44:48 UTC), taken shortly before the action

## Test source and target
- Source: Kali VM, 192.168.10.20/24, gateway 192.168.10.1
- Target: SOC-Ubuntu-SIEM, 192.168.20.10/24, SSH on TCP/22

## Current connectivity (observed)
- ping -c 3 192.168.20.10 from Kali: 3 of 3 replies, 0% packet loss, ttl=63 (routed through pfSense) (evidence_05)
- nc -zv -w 3 192.168.20.10 22 from Kali: (ssh) open
- Route on Kali: 192.168.20.10 via 192.168.10.1 dev eth0 src 192.168.10.20
- Route on SIEM: 192.168.10.0/24 via 192.168.20.1 dev enp0s8

## Relevant firewall configuration
- LAN: default allow LAN to any rule present. No RESP-001 rule exists yet. (evidence_06_lan_rules_before.png)
- SERVER (OPT1): pass any/any/any rule. (Attach screenshot: Firewall > Rules > SERVER)

## Services that must remain available
- pfSense GUI from Kali (http://192.168.10.1)
- Wazuh manager and dashboard on the SIEM
- SIEM internet access through its NAT adapter

## Rollback procedure
See rollback_procedure.md.

## Evidence of the initial state
- evidence_05_baseline_ping_nc_open.png (Kali: date -Is, ping, nc)
- evidence_06_lan_rules_before.png (LAN rule list). SERVER rule list screenshot: not yet captured
