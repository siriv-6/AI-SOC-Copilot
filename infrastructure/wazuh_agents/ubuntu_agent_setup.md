# Week 2 — Ubuntu Wazuh agent setup

Endpoint: SOC-Ubuntu-Web. Ubuntu agent configuration location: `/var/ossec/etc/ossec.conf`; log location: `/var/ossec/logs/ossec.log`. The troubleshooting transcript records network routing issues, a mistaken overlay destination, correction to the SOC manager destination and agent restarts. A duplicate-agent-ID remediation was also reported in the September evidence review. Private manager addresses and keys are withheld.

Local service state on 3 Dec 2026: `systemctl is-active wazuh-agent` returned `active`. September transcript reports dashboard detections for authentication failures; a later agent view reportedly showed Ubuntu active and Windows disconnected. Raw manager-side records are not bundled. Agent version and current manager connection remain unverified.

Sources: Week 2 revised plan Task 2; Week 4 report pp. 2, 5; supplied lab transcript and December service output.
