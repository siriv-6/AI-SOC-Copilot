# Arpith — AI agents and analyst dashboard

**AI-SOC Copilot | Phase II completion plan | Baseline: 19 December 2026**

## Starting position
Team member; branch `arpith_AI_Explainable` (remote 4be5be7). Phase II not started as reported by Siri. Existing agent workflow has been integrated into Siri's backend; do not rebuild it. Existing dashboard code and frontend technology are not yet confirmed. First confirm their location and stack with Siri; agree a frontend folder (proposed `frontend/`).

## Week 5 — Agent audit and dashboard (2–3 days)
### A1 — Start immediately (half day)

**Duration:** Half day. **Prerequisites:** Existing branch and corrected backend contract when published.

**Objective and scope:** Start immediately. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Run `git status --short`, `git branch --show-current`, `git ls-files`; identify frontend entry point, package manager, framework and startup commands. If no frontend exists, report this before choosing a stack with Siri.
2. Inspect existing Threat Hunter, MITRE, Explainability, Response Agent and LangGraph code; map graph order, input/output fields and fallback sources. Do not create duplicate agents or mapping logic.
3. Create a field mapping table: backend JSON path, type/unit, UI label, missing value, error handling. Include incident confidence 0–1, confidence_percent and direct /predict percent, native heuristic confidence and MITRE provenance.
4. Send Siri current branch/commit, stack, run commands, missing dependencies and contract questions. Start A2 with labelled fixtures while waiting.

#### Files to commit on your assigned branch

- `docs/agent_integration_map.md`
- `docs/frontend_setup.md (initial)`

**Acceptance criteria:** Existing stack and agent contract documented; blockers explicit.

**Original scope checklist (retained for traceability):**

- [ ] Report frontend stack, existing code, startup commands and blockers. Inspect existing agents and LangGraph when Siri publishes corrected backend; map Threat Hunter, MITRE, explanation and Response Planner outputs. Document fallback provenance, confidence units and native mapping preservation.
- [ ] Create `docs/agent_integration_map.md`: entry point, input/output mapping, missing fields, error states and integration fixes. Do not duplicate backend logic.
### A2 — Dashboard foundation (1–2 days; mock first)

**Duration:** 1–2 days. **Prerequisites:** A1 stack agreement; mock fixtures allowed.

**Objective and scope:** Dashboard foundation. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Reuse existing frontend; agree actual folder with Siri (frontend/ proposed only). Install dependencies using existing lockfile and run documented dev command. Do not replace stack without agreement.
2. Build overview and session incident list, JSON upload/replay, incident detail, evidence, risk/confidence, MITRE, explanation, recommendations, approval and audit panels. No persistent incident-list endpoint exists; label session data and mock fixtures.
3. Add loading, empty, malformed JSON, network error, missing fields and success states. Render absent values as unavailable; do not invent live counts. Keep recommendation and execution statuses separate.
4. Test local UI with labelled mock data and capture screenshots. Record actual setup command and dependency lockfile; remove credentials from config and use example environment file.

#### Files to commit on your assigned branch

- `Existing frontend source and lockfile (actual folder confirmed in A1)`
- `docs/frontend_setup.md`
- `docs/ui_evidence/A2/`
- `docs/ui_mock_test_results.md`

**Acceptance criteria:** Reproducible mock-labelled UI with all required states.

**Original scope checklist (retained for traceability):**

- [ ] Build overview, alert JSON submission/replay, incident detail, investigation, risk/confidence, MITRE, threat analysis, explanation, recommendations, approval and audit sections. Label mock data clearly; no fabricated live statistics. No persistent incident-list API currently; use session results initially.
- [ ] Add loading, empty, error, missing-field and success states. Provide reproducible frontend setup and dependency lockfile; agree folder with Siri.
### A3 — Live API integration (1 day; S2/S3 required)

**Duration:** 1 day. **Prerequisites:** S2/S3 contract and authorized test access.

**Objective and scope:** Live API integration. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Read API_CONTRACT, BACKEND_SETUP and actual examples. Configure base URL through local config; use agreed proxy/CORS, not public exposure. Verify GET /health.
2. Connect individual direct JSON to /analyze-alert and /soc-analysis; grouped alerts to /correlate-alerts and /investigate-incident with alerts array. Handle HTTP errors, body status error, timeout and partial incident errors.
3. Map incident_analysis, multi_agent_analysis and approval_request exactly; show normalized confidence as percent once, distinguish heuristic source, preserve IDs, timestamps, host, source, MITRE and fallback label. Do not infer absent fields.
4. Compare DDoS, PortScan and native examples with UI; coordinate Nithin genuine trace. Save sanitized request/response references and matching screenshots; log mismatches with owner.

#### Files to commit on your assigned branch

- `Existing frontend API client and views`
- `docs/dashboard_integration_results.md`
- `docs/ui_evidence/A3/`

**Acceptance criteria:** Actual API-driven UI; genuine trace or reproducible blocker.

**Original scope checklist (retained for traceability):**

- [ ] Use published `docs/API_CONTRACT.md`, `docs/api_examples/`, `docs/BACKEND_SETUP.md`. Connect GET /health, POST /analyze-alert, /correlate-alerts, /investigate-incident and /soc-analysis. Individual alerts are direct JSON; grouped alerts use alerts array. Handle HTTP 200 with body status error, 4xx/5xx and timeouts.
- [ ] Map incident_analysis and multi_agent_analysis fields, approval_request; distinguish normalized confidence from percent. Preserve original alert ID, timestamp, host and source. Do not invent missing data.
- [ ] Coordinate with Nithin for genuine alert trace; record actual response and matching UI evidence in `docs/dashboard_integration_results.md` or reproducible blocker.
**Acceptance:** one genuine alert trace or documented blocker; no mock data presented as real; agent contract agreed.

## Week 6 — Analyst decision support (2 days)
### A4 — Recommendation and approval UI

**Duration:** 2 days. **Prerequisites:** S5 decision contract; A3 live integration.

**Objective and scope:** Recommendation and approval UI. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Display incident evidence, explanation, MITRE and action categories with reasons, expected effects and cautions when supplied. Show insufficient evidence honestly.
2. Connect GET /approval-requests, GET /approval-requests/{request_id}, POST /approval-requests/{request_id}/decision and GET /approval-requests/{request_id}/audit. Use confirmed analyst/reason fields and authorized test session.
3. Require explicit approve/reject and reason; disable repeat submission while pending, refresh persisted record after response. Handle 404, 409, 422 and network failures. Display PENDING, APPROVED, REJECTED, NOT_REQUIRED separately from NOT_EXECUTED.
4. Test separate approved/rejected requests, duplicate click, stale status, incomplete agent output and fallback display. Compare audit with backend. No execution control until S6 contract.

#### Files to commit on your assigned branch

- `Frontend decision components/tests`
- `docs/ui_decision_tests.md`
- `docs/ui_evidence/A4/`

**Acceptance criteria:** Analyst can inspect and decide; UI matches persisted state.

**Original scope checklist (retained for traceability):**

- [ ] Display evidence, explanation, MITRE, immediate/investigation/containment/prevention actions and cautions. Show missing evidence honestly. Connect GET /approval-requests, GET /approval-requests/{request_id}, POST /approval-requests/{request_id}/decision, GET /approval-requests/{request_id}/audit using confirmed schema.
- [ ] Require explicit analyst decision and reason; prevent duplicate submissions while processing; refresh authoritative record. Show PENDING, APPROVED, REJECTED, NOT_REQUIRED and NOT_EXECUTED separately. Approval is not execution; do not enable execution controls before S6.
- [ ] Test success, rejection, conflicts, missing records, failed agent responses and fallback display. Record `docs/ui_decision_tests.md`.
**Acceptance:** analyst can inspect and decide; dashboard agrees with persisted backend status.

## Week 7 — Response controls (1–2 days)
### A5 — Execution result UI (depends on S6)

**Duration:** 1–2 days. **Prerequisites:** S6 execution contract and J3 test agreement.

**Objective and scope:** Execution result UI. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Read confirmed execution contract; do not guess endpoint. Show unavailable state if executor absent. Require explicit confirmation for eligible approved action only.
2. Disable duplicate submissions and handle authorization, validation, timeout and failure. Refresh authoritative status; distinguish real/simulated mode, execution, independent verification and rollback.
3. Display audit entries with timestamps, action/incident IDs, status and safe error details. Never infer success from approval or HTTP 200.
4. Test pending/rejected, approved simulation or authorized real action, failure and duplicate with Siri/Joy. Capture matching backend and UI evidence.

#### Files to commit on your assigned branch

- `Frontend execution/audit components and tests`
- `docs/ui_execution_tests.md`
- `docs/ui_evidence/A5/`

**Acceptance criteria:** UI reflects actual mode and outcome; no misleading success.

**Original scope checklist (retained for traceability):**

- [ ] Integrate only confirmed execution contract, with explicit confirmation, processing lockout, authorization errors and real vs simulated labels. Display actual result, failure, verification and rollback independently. Never infer success from approval or HTTP 200.
- [ ] Show audit trail and refresh after execution. Test rejected/no execution, approved/simulation or authorized real execution, failure and duplicate handling with Joy.
### A6 — Joint trace (half–1 day)

**Duration:** Half–1 day. **Prerequisites:** S7 joint run.

**Objective and scope:** Joint trace. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Join agreed scenario; capture source alert ID and backend response reference. Verify incident, risk, MITRE, evidence and recommendations.
2. Capture rejected request with no execution and separate approved request with explicit execution/simulation. Compare actual status, verification and rollback with Joy.
3. Submit sanitized screenshots and mismatch log to Siri; retest corrected UI and record final outcome.

#### Files to commit on your assigned branch

- `docs/ui_evidence/A6/`
- `docs/ui_joint_trace.md`
- `contribution to Siri’s end_to_end_test_results.md`

**Acceptance criteria:** UI trace reconciled with backend and independent evidence.

**Original scope checklist (retained for traceability):**

- [ ] Join Nithin/Siri/Joy scenario; capture original alert, investigation, rejection, separate approval, execution result, verification and rollback UI. Contribute to `docs/end_to_end_test_results.md`.
**Acceptance:** displayed states match backend and independent evidence; pending features labelled unavailable.

## Week 8 — UI stabilization and demo (2 days)
### A7 — Final validation

**Duration:** 2 days. **Prerequisites:** A6 results and candidate release.

**Objective and scope:** Final validation. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Run frontend tests and fresh install using documented lockfile. Test repeated submissions, missing data, loading, stale state, backend unavailable and recovery.
2. Remove misleading placeholders from demo path; retain explicitly labelled replay fallback. Capture final incident, evidence, decision, audit and execution status screens.
3. Document actual test counts, defects and fixes. Prepare startup order, live scenario, replay fallback and stop conditions; rehearse with Siri.
4. Submit reviewed PR with frontend code, lockfile and docs; resolve integration conflicts with Siri.

#### Files to commit on your assigned branch

- `docs/ui_regression_results.md`
- `docs/demo_checklist.md`
- `docs/frontend_setup.md`
- `docs/ui_evidence/final/`
- `frontend code/tests`

**Acceptance criteria:** Reproducible UI and truthful demo, reviewed PR.

**Original scope checklist (retained for traceability):**

- [ ] Test full flow, repeated submissions, missing data, loading/errors, stale state, backend unavailable and recovery. Remove misleading placeholders. Document UI tests and screenshots under `docs/ui_evidence/` (sanitized).
- [ ] Publish `docs/ui_regression_results.md`, `docs/demo_checklist.md` and frontend setup instructions. Prepare live scenario and labelled saved-alert replay fallback. Coordinate release commit with Siri; test fresh setup and final demonstration.
**Acceptance:** reproducible UI, actual data, complete status presentation and reviewed PR. Weeks 9–10 only for defects and contingency.

## Handoffs
Siri supplies API contract, examples and authorized test access; Nithin supplies real alert evidence; Joy supplies response verification. Send A1 status immediately; notify Siri at A3/A4/A5 completion and report blockers without waiting for the next week.

## Working rules and reporting
Repository: https://github.com/siriv-6/AI-SOC-Copilot. Work on the assigned branch; submit reviewed pull requests rather than pushing to another member’s branch. Never commit credentials, private logs, firewall backups, approval databases, model binaries or virtual environments. Sanitize evidence while preserving structure and consistent identifiers. Mark synthetic data and replays explicitly.

At each task completion, report: task ID, status (NOT STARTED / IN PROGRESS / BLOCKED / READY FOR REVIEW / ACCEPTED), commit hash, file paths, test results, evidence, blocker and next dependency. A file existing is not proof of a passing test. Estimates below are focused working time, not deadlines; waiting for dependencies is additional. Week labels retain the original plan, not calendar dates.

## GitHub upload procedure — every task

Assigned branch: `arpith_AI_Explainable`. Run from your repository root. If the branch differs or worktree has unrelated changes, stop and coordinate before switching. Do not use `git add .`, force push, or merge another member’s branch.

```powershell
git status --short
git branch --show-current
git fetch origin
git log -1 --oneline origin/arpith_AI_Explainable
```

Stage only the task deliverables listed above, using actual existing paths. Example (replace placeholder with the actual path; do not paste angle brackets literally):

```powershell
git add -- "PATH_TO_REVIEWED_FILE"
git diff --cached --stat
git diff --cached --check
git diff --cached
git status --short
git commit -m "Complete TASK-ID: short description"
git push origin HEAD:refs/heads/arpith_AI_Explainable
git ls-remote origin refs/heads/arpith_AI_Explainable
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

- [ ] A1: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] A2: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] A3: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] A4: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] A5: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] A6: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] A7: deliverables committed, evidence reviewed, acceptance met or blocker agreed.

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
