# Week 2 — Windows Wazuh agent setup

Endpoint: SOC-Windows10. The plan requires the Wazuh agent to send endpoint events to Joy's manager over agreed secure connectivity. The supplied Week 4 written update reports the agent was running; later troubleshooting reports that the Windows agent was disconnected and Print Spooler telemetry had not arrived. Current Windows VM state is saved, so there is no fresh service/manager evidence in the December output.

Configuration/verification references: Wazuh service `WazuhSvc`, agent configuration `ossec.conf`, Windows Event Viewer Security and System logs. Exact manager address, authentication material, installed agent version and final enrollment result are not included. A running service is not proof of ingestion.

Sources: Week 2 revised plan Task 2; Week 4 final evidence report pp. 2, 5; later troubleshooting transcript. Status: installation/running reported, final manager connection not independently verified.
