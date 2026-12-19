# Nithin — Wazuh infrastructure and alert validation

**AI-SOC Copilot | Phase II completion plan | Baseline: 19 December 2026**

## Starting position
Team member; branch `nithin-infrastructure` (c0c2933). Existing six Week 5 files reviewed. Three JSON fixtures are synthetic and lack original IDs/timestamps/MITRE/logs; repeated fixture is a single object. Ubuntu SSH and agent services reported active; manager receipt and Windows connectivity unverified. No actual backend/dashboard test evidence supplied. Retain existing fixtures; do not recreate or relabel as genuine.

## Week 5 — Finish genuine alert validation (2–3 days)
### N1 — Infrastructure verification (half–1 day; start now)

**Duration:** Half–1 day. **Prerequisites:** Access to existing lab; no topology changes without agreement.

**Objective and scope:** Infrastructure verification. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. On manager run `sudo systemctl status wazuh-manager` and `sudo /var/ossec/bin/agent_control -l`. Inspect recent records locally with `sudo tail -n 50 /var/ossec/logs/alerts/alerts.json`; do not upload raw output.
2. On Ubuntu run `sudo systemctl status wazuh-agent`, `hostnamectl`, `ip addr`; on Windows PowerShell run `Get-Service WazuhSvc`, `hostname`, `ipconfig`. Record time, agent ID, connected/disconnected state and actual manager receipt.
3. Compare topology with Joy; his SIEM address changed previously. Confirm whether labs are shared before changing any agent config. Record manager reachability and actual receipt, not just service running.
4. Capture sanitized screenshots of manager, agent list, Ubuntu/Windows state and corresponding received alert. Send topology and blockers privately to Siri/Joy.

#### Files to commit on your assigned branch

- `soc infrastructure/wazuh_ingestion_validation.md`
- `infrastructure/wazuh_agents/evidence/ updated sanitized evidence`
- `existing agent setup/config docs if changed`

**Acceptance criteria:** Manager receipt and agent states evidenced or unavailable explicitly documented.

**Original scope checklist (retained for traceability):**

- [ ] Confirm current manager IP, topology and whether Joy uses the same lab. Joy's SIEM changed from 192.168.10.40 to 192.168.20.10; do not change agent configuration until topology confirmed. Verify manager running, Ubuntu/Windows connected and manager actually receiving events. Capture timestamped evidence and record unavailable agents.
- [ ] Update `soc infrastructure/wazuh_ingestion_validation.md` and existing agent evidence. Report connectivity and blockers to Siri and Joy.
### N2 — Genuine alerts (1–2 days)

**Duration:** 1–2 days. **Prerequisites:** N1 or access to archived genuine alerts.

**Objective and scope:** Genuine alerts. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Recover existing manager records for failed authentication, multiple related failures, benign activity if recorded and one additional supported source. Coordinate Joy’s rule 2502 alert ID 1793783491.50400; agree SC-RESP-001. Do not generate unsafe events or fabricate rule IDs.
2. Save individual genuine records and a related-event array with distinct IDs/timestamps. Preserve original structure, rule, agent, MITRE, network and optional fields; redact sensitive values consistently and document substitutions. If benign activity produced no alert, record that absence and evidence rather than invent rule 0.
3. Validate each JSON using `python -m json.tool "<actual-file>"` (or python3). Confirm related array contains multiple distinct records. Keep existing synthetic files labelled; do not overwrite as genuine.
4. Update catalogue with scenario ID, source/target, actual alert/rule IDs, timestamps, severity, provenance, expected behaviour, actual result and evidence. Record missing fields and unavailable samples.
5. Send Siri/Arpith commit and exact paths; Siri owns parser fixes.

#### Files to commit on your assigned branch

- `soc infrastructure/test_data/genuine/ssh_failed_auth.json`
- `repeated_ssh_failures.json (array)`
- `benign_activity.json only if genuine alert exists`
- `additional_alert.json`
- `provenance.md`
- `soc infrastructure/test_data/test_scenarios.md`
- `soc infrastructure/test_data/alert_field_quality.md`
- `sanitized evidence`

**Acceptance criteria:** Genuine records usable without reconstruction; absent samples documented, synthetic kept separate.

**Original scope checklist (retained for traceability):**

- [ ] Recover original manager alert records for failed SSH authentication, repeated authentication failures (multiple related events with timestamps), benign activity where available, and one additional supported alert. Coordinate with Joy to recover rule 2502 alert 1793783491.50400; do not invent missing fields or reproduce unsafe activity.
- [ ] Sanitize copies consistently, preserving real IDs/timestamps where safe, rule, agent, MITRE, network and event structure. Record provenance and redactions. If benign activity has no Wazuh alert, document actual benign evidence and absence of alert; do not fabricate rule 0.
- [ ] Store under `soc infrastructure/test_data/genuine/` (proposed); retain existing synthetic fixtures and label them. Update `test_scenarios.md` with scenario ID, source, target, timestamps, rule, severity, expected/actual behavior and evidence. Agree proposed SC-RESP-001 with Joy/Siri.
**Acceptance:** valid sanitized genuine records with provenance, related-event set and documented missing fields; report unavailable records as blockers. Send branch/commit and paths to Siri/Arpith.
### N3 — API validation (half–1 day; S2/S3 required)

**Duration:** Half–1 day. **Prerequisites:** S2/S3 confirmed API and test window.

**Objective and scope:** API validation. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Use Siri’s actual private address. Run `tailscale ping <confirmed-address>` and on Windows `Test-NetConnection <confirmed-address> -Port 8000`; GET /health. Record actual reachability; do not expose public backend.
2. Submit individual JSON with `curl.exe -X POST "$base/analyze-alert" -H "Content-Type: application/json" --data-binary "@<actual-file>"` after setting $base to confirmed URL. For Linux use curl. Save response and HTTP status (curl -w option); check body status too.
3. Submit related alerts to /correlate-alerts and /investigate-incident using `{"alerts":[...]}` wrapper. Coordinate /soc-analysis because it persists approval records. Test missing optional fields and benign handling with Siri.
4. Record scenario ID, request path, HTTP/body status, preserved fields, counts, expected/actual grouping and error. Save sanitized actual responses. Report backend defects to Siri; do not implement parser/correlation.

#### Files to commit on your assigned branch

- `soc infrastructure/integration/week5_dashboard_integration_test_results.md`
- `soc infrastructure/integration/api_evidence/ sanitized request/response files`

**Acceptance criteria:** Reproducible API evidence and assigned issues.

**Original scope checklist (retained for traceability):**

- [ ] Confirm Tailscale ping, TCP reachability and /health using Siri's confirmed address and test window. Use only authorized test API. Submit individual alerts to /analyze-alert and grouped alerts to /correlate-alerts and /investigate-incident. Coordinate /soc-analysis with Siri to avoid unintended duplicate records.
- [ ] Record request, HTTP status, body status, preserved fields, correlation, benign behavior and errors. Update `soc infrastructure/integration/week5_dashboard_integration_test_results.md`; attach sanitized actual responses. Do not implement backend parser or correlation.
**Acceptance:** reproducible results, actual API evidence, failures assigned to Siri.

## Week 6 — Scenario support (half–1 day)
### N4 — Validate dashboard inputs (depends on A3/A4)

**Duration:** Half–1 day. **Prerequisites:** A3/A4 dashboard and N3 responses.

**Objective and scope:** Validate dashboard inputs. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Coordinate running UI with Arpith. Compare original alert, API result and UI for IDs, timestamps, source/target, rule, risk, MITRE, explanation and recommendation.
2. Test related-event display, missing fields and benign scenario; distinguish session list from persistent storage. Capture sanitized matching screenshots and record missing or incorrect fields.
3. Assign backend discrepancies to Siri and display discrepancies to Arpith. Retest after fixes and update integration report.

#### Files to commit on your assigned branch

- `soc infrastructure/integration/week5_dashboard_integration_test_results.md`
- `soc infrastructure/integration/dashboard_evidence/`

**Acceptance criteria:** One genuine trace or reproducible blocker; actual UI evidence.

**Original scope checklist (retained for traceability):**

- [ ] Compare original alert and API output against dashboard IDs, timestamps, source, risk and mapping. Test repeated-event and missing-field display; report discrepancies to Arpith. Supply additional genuine samples if requested.
**Acceptance:** at least one genuine trace or reproducible blocker; update existing integration report.

## Week 7 — Joint scenario (half–1 day)
### N5 — Detection-to-response evidence

**Duration:** Half–1 day. **Prerequisites:** Joint authorized scenario with Joy/Siri/Arpith.

**Objective and scope:** Detection-to-response evidence. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Agree scenario ID, lab source, test window and expected alert. Use existing authorized event procedure; no firewall changes or approvals on behalf of others.
2. Confirm manager receipt and preserve exact sanitized alert with timestamp and provenance. If live unavailable, use labelled replay and record why.
3. Send alert to Siri; compare displayed ID with Arpith and record timeline through recommendation. Supply detection evidence to joint report.

#### Files to commit on your assigned branch

- `soc infrastructure/test_data/test_scenarios.md`
- `soc infrastructure/integration/joint_detection_trace.md`
- `sanitized evidence`

**Acceptance criteria:** Detection trace matches joint scenario or replay limitation recorded.

**Original scope checklist (retained for traceability):**

- [ ] Coordinate authorized lab event with Joy, verify manager receipt and supply exact alert record to Siri. Confirm dashboard trace with Arpith. Do not perform firewall actions or approve on behalf of another analyst. If live generation unavailable, use labelled replay with agreed evidence.
- [ ] Record scenario timeline and detection evidence in existing scenario catalogue; contribute to `docs/end_to_end_test_results.md` via Siri.

## Week 8 — Infrastructure handoff (half–1 day)
### N6 — Final reproducibility

**Duration:** Half–1 day. **Prerequisites:** N5 evidence and final release candidate.

**Objective and scope:** Final reproducibility. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Recheck manager/agent availability and reproducible startup instructions; document actual topology and unavailable machines. Do not claim all connected without evidence.
2. Count attempted scenarios, manager alerts received, API successes and failures separately; record time window, sample size and conditions. Send measurements to Siri.
3. Reconcile catalogue, evidence paths and integration issues; verify sanitized files open and JSON validates. Submit PR and assist final demo.

#### Files to commit on your assigned branch

- `soc infrastructure/final_infrastructure_validation.md`
- `soc infrastructure/integration/infrastructure_metrics.csv`
- `updated existing setup and evidence docs`

**Acceptance criteria:** Reproducible source data, measured counts and limitations.

**Original scope checklist (retained for traceability):**

- [ ] Recheck manager/agents, startup instructions and evidence; provide scenario counts, attempted/received alerts and failures with test conditions. Do not claim SOC efficiency improvements. Update `soc infrastructure/final_infrastructure_validation.md` and sanitized evidence paths; review PR with Siri.
**Acceptance:** reliable documented alert source, traceable samples, integration results and known limitations. Weeks 9–10: resolve infrastructure blockers only.

## Dependencies and reporting
N1/N2 can start now. N3 waits for Siri's test access; N4 waits for Arpith; N5 requires joint lab agreement. Report N1 topology immediately and N2 sample paths as soon as available. Existing branch is the source of truth; no second API or duplicate backend implementation.

## Working rules and reporting
Repository: https://github.com/siriv-6/AI-SOC-Copilot. Work on the assigned branch; submit reviewed pull requests rather than pushing to another member’s branch. Never commit credentials, private logs, firewall backups, approval databases, model binaries or virtual environments. Sanitize evidence while preserving structure and consistent identifiers. Mark synthetic data and replays explicitly.

At each task completion, report: task ID, status (NOT STARTED / IN PROGRESS / BLOCKED / READY FOR REVIEW / ACCEPTED), commit hash, file paths, test results, evidence, blocker and next dependency. A file existing is not proof of a passing test. Estimates below are focused working time, not deadlines; waiting for dependencies is additional. Week labels retain the original plan, not calendar dates.

## GitHub upload procedure — every task

Assigned branch: `nithin-infrastructure`. Run from your repository root. If the branch differs or worktree has unrelated changes, stop and coordinate before switching. Do not use `git add .`, force push, or merge another member’s branch.

```powershell
git status --short
git branch --show-current
git fetch origin
git log -1 --oneline origin/nithin-infrastructure
```

Stage only the task deliverables listed above, using actual existing paths. Example (replace placeholder with the actual path; do not paste angle brackets literally):

```powershell
git add -- "PATH_TO_REVIEWED_FILE"
git diff --cached --stat
git diff --cached --check
git diff --cached
git status --short
git commit -m "Complete TASK-ID: short description"
git push origin HEAD:refs/heads/nithin-infrastructure
git ls-remote origin refs/heads/nithin-infrastructure
```

If remote has diverged or push is rejected, stop and coordinate; no force push. Open a PR to the agreed integration target after review, not directly to main. Confirm remote commit and send file links. Public repository: never upload secrets, private logs, actual private access details, database files, model binaries, firewall backups, venv or node_modules. Use sanitized evidence and consistent aliases.

## Required test-result template (one entry per case)

```text
Task ID:
Scenario ID:
Date/time and timezone:
Commit / environment:
Mode: LIVE LAB / REPLAY / SYNTHETIC / SIMULATION (as applicable)
Input file / alert ID / request ID:
Steps and endpoint (if applicable):
Expected result:
Actual result / HTTP and body status:
Evidence file paths:
PASS / FAIL / PENDING / BLOCKED:
Issue and owner:
Retest result:
```

## Task completion checklist

- [ ] N1: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] N2: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] N3: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] N4: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] N5: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] N6: deliverables committed, evidence reviewed, acceptance met or blocker agreed.

## Handoff message template

```text
Task ID and status:
Branch and verified remote commit:
Files uploaded (links):
Tests attempted / passed / failed / pending:
Evidence and mode:
Blocker / owner:
Next dependency and proposed check-in:
```
