# Week 5 — Alert ingestion and field-quality notes

December Ubuntu service checks show SSH and wazuh-agent active. Manager-side validation and Windows current agent status are not directly established by those checks. The existing branch already contains three synthetic alert-shaped JSON fixtures and a catalogue (commit 0f416fe). Their JSON syntax was validated in PowerShell. They are not original Wazuh exports and do not satisfy the Week 5 requirement for genuine sanitized alerts.

| Requirement | Evidence status |
|---|---|
| Failed authentication | Local September SSH log evidence; manager rules reported |
| Repeated-event alert | Rule 2502 / severity 10 reported; raw alert unavailable |
| Benign sample | Synthetic fixture only |
| Additional real alert | Not supplied |
| Actual alert identifiers/timestamps | Not supplied for manager alerts |
| Backend schema compatibility | Not independently verified |

Handoff to Siri: existing fixtures may support parser development as synthetic examples only. Obtain the unchanged real alert record from the manager, sanitize a copy, and preserve original field structure and provenance. No backend result is asserted. Sources: Week 5 plan Task 1, Week 4 report, later transcript, December commit and service output.
