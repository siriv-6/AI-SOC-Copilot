# Response Test Environment

Mode: REAL LAB ACTION

## Virtual machines (VirtualBox, isolated lab)
| VM | Role | Network | Address |
|----|------|---------|---------|
| SOC-pfsense (pfSense 2.7.2-RELEASE) | Firewall and router | WAN: NAT, LAN: host-only adapter, OPT1 "SERVER": internal network soc-server | WAN 10.0.2.15, LAN 192.168.10.1/24, OPT1 192.168.20.1/24 |
| Kali-Linux | Test source and verifier | Host-only adapter (same network as pfSense LAN) | 192.168.10.20/24, gateway 192.168.10.1 |
| SOC-Ubuntu-SIEM (Wazuh) | Test target | Internal network soc-server (enp0s8), NAT (enp0s3) | 192.168.20.10/24, route to 192.168.10.0/24 via 192.168.20.1 |

## Services involved
- SSH (OpenSSH server) on the SIEM, TCP/22, test account soc-test (password not stored in this repository)
- pfSense web GUI at http://192.168.10.1 (HTTP, port 80)
- Wazuh manager and dashboard on the SIEM

## Tools used
- nc, ping and ssh on Kali
- pfSense GUI for the firewall rule
- Wazuh alerts file /var/ossec/logs/alerts/alerts.json on the SIEM

## Scope and limits
- The action affects only Kali -> 192.168.20.10 on TCP/22.
- No automatic blocking or account disabling is run against real systems.
- No secrets, passwords or configuration backups are committed to the repository.
