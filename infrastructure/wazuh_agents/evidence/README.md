# Additional Wazuh agent evidence (September 2026)

These screenshots supplement the existing Week 1–5 documentation and Week 4 screenshot package. They show historical observations, not new tests. Selected images were cropped or masked for publication; VPN addresses are omitted. Original captures should be retained privately.

| Evidence | Observed result | Limit |
|---|---|---|
| `windows_agent_running.png` | WazuhSvc running after restart | No manager acknowledgement shown |
| `ubuntu_agent_running.png` | Wazuh agent enabled and active on 17 September; startup identifies v4.14.7 | Local service status only |
| `manager_ping.png` | 4 packets transmitted, 4 received, 0% loss | Destination omitted in public crop; no application-level verification |
| `manager_tcp_reachability.png` | TCP 1514 connection test succeeded on 17 September; agent log shows connection attempts and closures | TCP reachability does not prove registration or alert ingestion |
| `ubuntu_ssh_and_monitoring.png` | SSH active; local FIM, SCA and rootcheck logs on 19 September | No confirmed connected-to-server line in displayed grep output |
| `ubuntu_monitoring_after_restart.png` | Journald monitoring and local assessment modules started after agent restart on 19 September | Does not prove manager received events |

The manager address was changed on 19 September and the agent restarted, according to the original screenshot. Neither address is published here. Manager-side agent status and genuine alert exports are still needed. No Wazuh rule IDs, alert IDs or API responses are inferred from these images.

## Other evidence

- [Windows VM storage and networking](../../vm_setup/windows/evidence/windows_vm_storage_network.png): 50 GB virtual disk, host-only adapter and NAT adapter.
- [Week 3 service scan](../../../week3_tests/evidence/TEST-002_service_scan.png): historical lab scan, 2 September 2026 at 13:29 EDT; SSH on port 22, 999 TCP ports closed in the scanned set; original output named `test-002-service-scan.txt`. Target identified as Linux by the scanner, not as Windows. This is execution evidence, not a Wazuh alert.

## Remaining handoff

Retrieve saved test output files from Kali, ask the SIEM owner for original sanitized Wazuh JSON alerts corresponding to the test timestamps, and obtain backend/dashboard verification from the relevant team members. Do not treat local service status as end-to-end success.
