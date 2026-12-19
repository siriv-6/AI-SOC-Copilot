# Nithin — Wazuh infrastructure and alert validation

**AI-SOC Copilot | Phase II completion plan | Baseline: 19 December 2026**

## Starting position
Team member; branch `nithin-infrastructure` (c0c2933). Existing six Week 5 files reviewed. Three JSON fixtures are synthetic and lack original IDs/timestamps/MITRE/logs; repeated fixture is a single object. Ubuntu SSH and agent services reported active; manager receipt and Windows connectivity unverified. No actual backend/dashboard test evidence supplied. Retain existing fixtures; do not recreate or relabel as genuine.

## Week 5 — Finish genuine alert validation (2–3 days)
### N1 — Infrastructure verification (half–1 day; start now)
- [ ] Confirm current manager IP, topology and whether Joy uses the same lab. Joy's SIEM changed from 192.168.10.40 to 192.168.20.10; do not change agent configuration until topology confirmed. Verify manager running, Ubuntu/Windows connected and manager actually receiving events. Capture timestamped evidence and record unavailable agents.
- [ ] Update `soc infrastructure/wazuh_ingestion_validation.md` and existing agent evidence. Report connectivity and blockers to Siri and Joy.
### N2 — Genuine alerts (1–2 days)
- [ ] Recover original manager alert records for failed SSH authentication, repeated authentication failures (multiple related events with timestamps), benign activity where available, and one additional supported alert. Coordinate with Joy to recover rule 2502 alert 1793783491.50400; do not invent missing fields or reproduce unsafe activity.
- [ ] Sanitize copies consistently, preserving real IDs/timestamps where safe, rule, agent, MITRE, network and event structure. Record provenance and redactions. If benign activity has no Wazuh alert, document actual benign evidence and absence of alert; do not fabricate rule 0.
- [ ] Store under `soc infrastructure/test_data/genuine/` (proposed); retain existing synthetic fixtures and label them. Update `test_scenarios.md` with scenario ID, source, target, timestamps, rule, severity, expected/actual behavior and evidence. Agree proposed SC-RESP-001 with Joy/Siri.
**Acceptance:** valid sanitized genuine records with provenance, related-event set and documented missing fields; report unavailable records as blockers. Send branch/commit and paths to Siri/Arpith.
### N3 — API validation (half–1 day; S2/S3 required)
- [ ] Confirm Tailscale ping, TCP reachability and /health using Siri's confirmed address and test window. Use only authorized test API. Submit individual alerts to /analyze-alert and grouped alerts to /correlate-alerts and /investigate-incident. Coordinate /soc-analysis with Siri to avoid unintended duplicate records.
- [ ] Record request, HTTP status, body status, preserved fields, correlation, benign behavior and errors. Update `soc infrastructure/integration/week5_dashboard_integration_test_results.md`; attach sanitized actual responses. Do not implement backend parser or correlation.
**Acceptance:** reproducible results, actual API evidence, failures assigned to Siri.

## Week 6 — Scenario support (half–1 day)
### N4 — Validate dashboard inputs (depends on A3/A4)
- [ ] Compare original alert and API output against dashboard IDs, timestamps, source, risk and mapping. Test repeated-event and missing-field display; report discrepancies to Arpith. Supply additional genuine samples if requested.
**Acceptance:** at least one genuine trace or reproducible blocker; update existing integration report.

## Week 7 — Joint scenario (half–1 day)
### N5 — Detection-to-response evidence
- [ ] Coordinate authorized lab event with Joy, verify manager receipt and supply exact alert record to Siri. Confirm dashboard trace with Arpith. Do not perform firewall actions or approve on behalf of another analyst. If live generation unavailable, use labelled replay with agreed evidence.
- [ ] Record scenario timeline and detection evidence in existing scenario catalogue; contribute to `docs/end_to_end_test_results.md` via Siri.

## Week 8 — Infrastructure handoff (half–1 day)
### N6 — Final reproducibility
- [ ] Recheck manager/agents, startup instructions and evidence; provide scenario counts, attempted/received alerts and failures with test conditions. Do not claim SOC efficiency improvements. Update `soc infrastructure/final_infrastructure_validation.md` and sanitized evidence paths; review PR with Siri.
**Acceptance:** reliable documented alert source, traceable samples, integration results and known limitations. Weeks 9–10: resolve infrastructure blockers only.

## Dependencies and reporting
N1/N2 can start now. N3 waits for Siri's test access; N4 waits for Arpith; N5 requires joint lab agreement. Report N1 topology immediately and N2 sample paths as soon as available. Existing branch is the source of truth; no second API or duplicate backend implementation.

## Working rules and reporting
Repository: https://github.com/siriv-6/AI-SOC-Copilot. Work on the assigned branch; submit reviewed pull requests rather than pushing to another member’s branch. Never commit credentials, private logs, firewall backups, approval databases, model binaries or virtual environments. Sanitize evidence while preserving structure and consistent identifiers. Mark synthetic data and replays explicitly.

At each task completion, report: task ID, status (NOT STARTED / IN PROGRESS / BLOCKED / READY FOR REVIEW / ACCEPTED), commit hash, file paths, test results, evidence, blocker and next dependency. A file existing is not proof of a passing test. Estimates below are focused working time, not deadlines; waiting for dependencies is additional. Week labels retain the original plan, not calendar dates.
