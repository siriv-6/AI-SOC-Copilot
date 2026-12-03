# Week 4 — Security scenario mapping

Scope: authorized isolated lab only. Evidence from the 16 September final report is distinguished from later 19 September transcript and December retrieval of September SSH logs.

| Scenario | Source → target | Execution evidence | SIEM outcome |
|---|---|---|---|
| SC-01 | Kali → Ubuntu | Earlier host discovery and SSH service enumeration evidenced; later NAT run reported five hosts and SSH/HTTP services | No matching alert reported in later transcript; no raw record |
| SC-02 | Kali → Ubuntu | Earlier Apache listening and Nikto completion evidenced; later run reported | No matching alert reported; missing Apache access-log collection reported, not independently verified here |
| SC-03 | Kali → Ubuntu | Three failed password entries in September 19 SSH journal | Wazuh rules 5760 (5) and 2502 (10) reported in later transcript; actual alert IDs not supplied |
| SC-04 | Windows → Windows | Later transcript reports Spooler restart and local event; earlier evidence report did not substantiate it | Windows telemetry not received per later transcript; final connection status unknown |

Source: Week 4 final evidence review pp. 2–5 and 6–12; subsequent lab transcript; supplied Ubuntu journal screenshot. A missing alert is not evidence that the underlying activity did not happen. No actual Wazuh JSON supplied. See individual summaries.
