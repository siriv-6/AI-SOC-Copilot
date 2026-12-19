# Joy — Response infrastructure and independent validation

**AI-SOC Copilot | Phase II completion plan | Baseline: 19 December 2026**

## Starting position
Team member; branch `joy-infrastructure` (ac7b369), folder `infrastructure/response/`. Nine documents and twelve screenshot filenames located. Manual RESP-001 block and rollback reported PASS; screenshots not independently reviewed. Task 3 provisionally accepted, Task 4 integrated stages pending. Do not repeat completed manual work without reason. Lab uses pfSense 2.7.2, dedicated Kali source 192.168.10.20 and SIEM SSH destination 192.168.20.10 TCP/22; confirm still current.

## Week 5 — Safety and evidence (1–2 days; start now)
### J1 — Resolve review findings

**Duration:** 1–2 days. **Prerequisites:** Existing RESP-001 documentation and evidence; no new action authorized.

**Objective and scope:** Resolve review findings. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Confirm lab availability and current scope with Nithin/Siri. Review existing pfSense manual RESP-001 evidence rather than repeat it. Recover sanitized original rule 2502 alert if available and agree scenario ID.
2. Review existing 12 screenshot files, clarify baseline timestamps 09:39:52 and 09:44:48 UTC, and locate missing SERVER rules/Wazuh dashboard evidence if available. Record unavailable evidence; do not recreate historical screenshots.
3. Review global state reset disruption, unique rule identity, maximum duration/expiry, targeted state handling, management access and recovery. Research supported authenticated interface feasibility only; do not install/enable services or make firewall changes.
4. Update action specification and rollback with exact permitted scope privately agreed, verification, stop conditions and recovery. If targeted handling or interface unsupported, mark real automation blocked and recommend labelled simulation.
5. Send Siri evidence paths, feasibility and unresolved safety issues. Historical manual PASS remains separate from integrated tests.

#### Files to commit on your assigned branch

- `infrastructure/response/response_action_spec.md`
- `rollback_procedure.md`
- `response_capability_audit.md`
- `response_test_results.md`
- `response_baseline.md if clarification needed`
- `interface_feasibility.md`
- `existing sanitized evidence`

**Acceptance criteria:** Evidence reviewed; safe scope and recovery agreed or real automation blocked.

**Original scope checklist (retained for traceability):**

- [ ] Confirm lab availability, authorized scope and manager address with Nithin. Recover sanitized original rule 2502 alert 1793783491.50400 if available; agree scenario ID (proposed SC-RESP-001).
- [ ] Provide existing screenshot evidence for independent review, clarify baseline timestamps 09:39:52 vs 09:44:48 UTC, missing SERVER rules and Wazuh dashboard evidence. Verify availability of services rather than inferring it from rule scope.
- [ ] Review global state reset risk; document a supported targeted approach or blocker. Specify unique rule identity, maximum duration/expiry, recovery and verification requirements. Investigate supported authenticated programmatic interface only; do not install/enable new services or execute new firewall changes without joint authorization.
- [ ] Update existing `response_action_spec.md`, `rollback_procedure.md`, `response_capability_audit.md` and `response_test_results.md`. Record any unavailable evidence honestly.
**Acceptance:** Siri reviews evidence and safe scope; no global reset in proposed automation, or real automation blocked. No credentials or backups in repo.

## Week 6 — Approval validation (half–1 day; S2/S3 required)
### J2 — Test current approval-only workflow

**Duration:** Half–1 day. **Prerequisites:** S2/S3 isolated approval API; A4 for UI checks.

**Objective and scope:** Test current approval-only workflow. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Obtain confirmed contract and authorized test access. Use synthetic or agreed alert to create separate pending requests; record request IDs and initial state.
2. Test missing required input, pending/no execution, rejection/no execution, approval recorded but NOT_EXECUTED, duplicate creation, repeated decision and audit retrieval. Compare HTTP and body statuses; no firewall action is expected.
3. Verify no target change from approval using agreed read-only baseline checks if lab available. Compare persisted record and audit with Arpith when UI ready.
4. Update matrix per case with expected/actual, request ID, mode, evidence, PASS/FAIL/PENDING. Do not mark execution or allowlist tests passed before implementation.

#### Files to commit on your assigned branch

- `infrastructure/response/response_validation_matrix.md`
- `response_test_results.md`
- `evidence/approval/ sanitized responses`

**Acceptance criteria:** Decisions and audit match; no execution caused by approval.

**Original scope checklist (retained for traceability):**

- [ ] Use Siri's confirmed API contract and isolated test DB. Test valid recommendation, missing input, pending/no execution, rejection/no execution, approval recorded but NOT_EXECUTED, duplicate request, repeated decision and audit retrieval. Use separate requests for approval and rejection.
- [ ] Update `response_validation_matrix.md` and `response_test_results.md` with request IDs, expected/actual statuses, sanitized responses and evidence. Do not mark target allowlist or execution tests PASS until implemented.
- [ ] Coordinate dashboard status checks with Arpith when A4 ready.
**Acceptance:** recorded decisions and audit match actual results; no firewall change caused by approval.

## Week 7 — Controlled response validation (1–2 days; S6 required)
### J3 — Independent verification

**Duration:** 1–2 days. **Prerequisites:** S6 contract; explicit authorization and safety gate for real action.

**Objective and scope:** Independent verification. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Review executor/simulation contract with Siri: allowed action/target, approval, actor authorization, timeout, duplicate prevention, recovery and stop conditions. If safety gate unavailable, test simulation only.
2. Run validation matrix for missing/out-of-scope input, unapproved/rejected request, failure/timeout, approved permitted action, duplicate and rollback. Use test doubles/simulation for failure cases; do not disrupt real services.
3. For explicitly authorized real lab run only, use agreed read-only baseline and independent verification procedure from existing RESP-001 documents. Confirm intended effect, unrelated service availability and restored state; stop on unexpected disruption and follow agreed recovery. No global state reset.
4. Compare backend execution/audit and UI with actual evidence. Simulation verifies simulated outcome only; do not claim physical block. Record verification and rollback independently.
5. Update integrated report and matrix with mode, IDs, times, evidence and blockers; keep historical manual result separate.

#### Files to commit on your assigned branch

- `infrastructure/response/integrated_response_test_results.md`
- `response_validation_matrix.md`
- `response_test_results.md`
- `evidence/integrated/`
- `issue_log.md`

**Acceptance criteria:** Truthful scoped result, independent verification and recovery, or documented simulation/blocker.

**Original scope checklist (retained for traceability):**

- [ ] Review Siri's executor or simulation contract, exact allowed target, approval enforcement, timeout, duplicate protection and recovery. Agree test window, authorization and stop conditions. If interface or safety gate unavailable, validate clearly labelled simulation; do not claim actual block.
- [ ] Test missing/out-of-scope input, unapproved/rejected requests, execution failure, approved permitted action, duplicate handling and rollback. For authorized real lab action only, independently verify baseline, effect and restored connectivity; verify unrelated services remain available. Stop if unexpected disruption; follow agreed recovery. Do not reset entire firewall state table as an automated step.
- [ ] Compare backend audit and Arpith's UI with independent evidence. Simulation verifies simulated outcome only, not physical network state. Record verification and rollback separately.
- [ ] Update `integrated_response_test_results.md`, `response_validation_matrix.md`, `response_test_results.md` and evidence folder. Keep manual historical PASS separate from integrated run.
**Acceptance:** truthful mode/status, scoped action, independent verification, recovery and audit reconciliation; blockers documented.
### J4 — Joint demonstration (half day)

**Duration:** Half day. **Prerequisites:** S7 joint run and J3 readiness.

**Objective and scope:** Joint demonstration. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Agree scenario with Nithin and Siri; record original alert ID and approved test mode. Confirm rejected request has no execution.
2. Observe separate approved request and explicit execution/simulation. Verify outcome and rollback as applicable; compare UI and audit with Arpith.
3. Send chronological evidence and unresolved discrepancies to Siri; mark untested stages pending.

#### Files to commit on your assigned branch

- `infrastructure/response/joint_response_trace.md`
- `evidence/joint/`
- `contribution to Siri’s end_to_end_test_results.md`

**Acceptance criteria:** Joint response trace matches independent evidence.

**Original scope checklist (retained for traceability):**

- [ ] Coordinate Nithin's alert, Siri's decision/execution and Arpith's UI. Confirm rejected request has no effect and approved separate request follows agreed mode. Contribute evidence to `docs/end_to_end_test_results.md`.

## Week 8 — Final response evidence (half–1 day)
### J5 — Close response workstream

**Duration:** Half–1 day. **Prerequisites:** J3/J4 results.

**Objective and scope:** Close response workstream. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Reconcile matrix and issue log; count attempted/passed/failed/pending cases by mode. Separate manual historical evidence from integrated simulation or real execution.
2. Review recovery instructions and evidence paths; record limitations, unavailable screenshots and unverified stages. Confirm no credentials or firewall backups in Git.
3. Submit reviewed PR, share final evidence with Siri/Arpith and assist demo. Weeks 9–10 only for safety/verification defects.

#### Files to commit on your assigned branch

- `infrastructure/response/final_response_validation.md`
- `response_validation_matrix.md`
- `issue_log.md`
- `existing response docs and sanitized evidence`

**Acceptance criteria:** All applicable cases evidenced; no false automation claim.

**Original scope checklist (retained for traceability):**

- [ ] Reconcile issue log, test counts, failures, mode, verification and rollback evidence. Update existing response docs and `infrastructure/response/final_response_validation.md`. Provide reproducible manual recovery instructions and limitations. Review PR with Siri; assist final demo.
**Acceptance:** all applicable cases evidenced, pending cases explained, no false claim of automation. Weeks 9–10: resolve safety or verification blockers only.

## Dependencies
J1 starts now. J2 waits for Siri's isolated API; dashboard checks wait for Arpith. J3 real action requires explicit lab authorization, safe interface and agreed rollback; simulation is permitted by original plan. Siri owns executor implementation; do not create a second response API.

## Working rules and reporting
Repository: https://github.com/siriv-6/AI-SOC-Copilot. Work on the assigned branch; submit reviewed pull requests rather than pushing to another member’s branch. Never commit credentials, private logs, firewall backups, approval databases, model binaries or virtual environments. Sanitize evidence while preserving structure and consistent identifiers. Mark synthetic data and replays explicitly.

At each task completion, report: task ID, status (NOT STARTED / IN PROGRESS / BLOCKED / READY FOR REVIEW / ACCEPTED), commit hash, file paths, test results, evidence, blocker and next dependency. A file existing is not proof of a passing test. Estimates below are focused working time, not deadlines; waiting for dependencies is additional. Week labels retain the original plan, not calendar dates.

## GitHub upload procedure — every task

Assigned branch: `joy-infrastructure`. Run from your repository root. If the branch differs or worktree has unrelated changes, stop and coordinate before switching. Do not use `git add .`, force push, or merge another member’s branch.

```powershell
git status --short
git branch --show-current
git fetch origin
git log -1 --oneline origin/joy-infrastructure
```

Stage only the task deliverables listed above, using actual existing paths. Example (replace placeholder with the actual path; do not paste angle brackets literally):

```powershell
git add -- "PATH_TO_REVIEWED_FILE"
git diff --cached --stat
git diff --cached --check
git diff --cached
git status --short
git commit -m "Complete TASK-ID: short description"
git push origin HEAD:refs/heads/joy-infrastructure
git ls-remote origin refs/heads/joy-infrastructure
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

- [ ] J1: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] J2: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] J3: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] J4: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] J5: deliverables committed, evidence reviewed, acceptance met or blocker agreed.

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
