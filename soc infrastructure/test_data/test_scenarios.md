# SOC Test Scenarios Catalogue

These JSON files are synthetic test fixtures for SOC alert validation.

| File | Rule ID | Level | Scenario |
|---|---|---|---|
| ssh_failed_auth.json | 5760 | 5 | SSH authentication failure |
| repeated_ssh_failures.json | 2502 | 10 | Repeated password failures |
| benign_activity.json | 0 | 0 | Normal HTTP activity |

Rule IDs and severity levels are fixture values and require verification against the deployed Wazuh ruleset.
