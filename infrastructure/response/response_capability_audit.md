# Response Capability Audit

Mode: REAL LAB ACTION

Available response mechanism: pfSense 2.7.2-RELEASE firewall (VM SOC-pfsense), managed through its web GUI at http://192.168.10.1 from the Kali VM.

Test environment: Isolated VirtualBox lab.
- Kali Linux VM: 192.168.10.20/24 on the pfSense LAN (VirtualBox host-only adapter), gateway 192.168.10.1.
- pfSense: LAN 192.168.10.1/24, OPT1 "SERVER" 192.168.20.1/24 (internal network "soc-server"), WAN on NAT.
- SOC-Ubuntu-SIEM VM (Wazuh): 192.168.20.10/24 on the SERVER network, SSH enabled, test account soc-test.

Required permissions: pfSense admin access to add and delete a firewall rule on the LAN interface. Admin credentials are not stored in this repository.

Dedicated test target: Kali (192.168.10.20) as the test source, SIEM SSH service (192.168.20.10, TCP/22) as the protected service.

Potential disruption:
- The rule matches only source 192.168.10.20 to destination 192.168.20.10 on TCP port 22.
- Access to the pfSense GUI, Wazuh dashboard and other services is not matched by the rule.
- Existing connections can stay open until states are reset, so states are reset after applying and after removing the rule.

Monitoring dependencies:
- Wazuh on the SIEM reads local logs, so the failed-login alert does not depend on the firewall rule.
- The SIEM's address changed from 192.168.10.40 to 192.168.20.10 for this test. Any Wazuh agent configured with the old manager address must be updated before it reports again.

Recommended action: Temporary pfSense LAN block rule (RESP-001) for Kali -> 192.168.20.10 TCP/22, verified with nc, then removed.

Alternative simulation: Not needed. If the lab cannot be used, a dry run would be documented as SIMULATION and not reported as a successful real response.
