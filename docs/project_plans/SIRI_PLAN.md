# Siri — Backend, ML and integration

**AI-SOC Copilot | Phase II completion plan | Baseline: 19 December 2026**

## Starting position
Team member; lead backend and technical evaluation. Current branch `integration/arpith-agents-clean`, local commit `dbc1d01`; remote integration branch `5a2d0e5`, remote backend `e3aeb69`. Five production corrections, pytest.ini and two regression test files remain uncommitted. 247 tests passed. Actual DDoS/PortScan API retest passed; native Wazuh 3/4 scenario acceptance, all four safety checks passed. Benign synthetic event returned Unknown/MEDIUM; resume 65F.5C.3.6A. Original DB and model hashes verified. Old local backend contains oversized historical blobs; do not merge or force-push it. Ollama CPU inference timed out; labelled deterministic fallback is available. Approval is implemented but execution is not authorized or performed. Real alert, UI and execution acceptance remain open.

## Week 5 — Handoff and real-alert integration
### S1 — Essential API verification (3–5 hours; start now)

**Duration:** 3–5 hours remaining, subject to fixes. **Prerequisites:** Existing venv, trained model and isolated TestClient scripts.

**Objective and scope:** Essential API verification. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Resume at 65F.5C.3.6A. Inspect `backend/services/alert_prediction_service.py`, `risk_assessment_service.py` and parser. The synthetic rule-level-zero HTTP check returned Unknown/MEDIUM (35); determine how to identify genuinely benign activity without treating all unknown events as benign. Add regression cases for benign, unknown and mapped events; do not change expected results merely to pass.
2. Re-run `python -m pytest -q --tb=short` and `python -m pip check`. Keep the explicit pytest allowlist; review legacy scripts before executing them. Record the new count, not just the historical 247.
3. Reuse the existing isolated TestClient scripts in `data/api_handoff_test/`. Patch ApprovalService before importing backend.main; use a unique DB and SOC_LLM_ENABLED=false. Verify original DB hash before and after. Repeat four native scenarios after the fix; retain before/after JSON. Native confidence is heuristic, not calibrated probability.
4. Test `/correlate-alerts` with `{"alerts":[...]}` using two distinct related alerts and an unrelated or out-of-window control. Verify grouping, counts, original IDs and timestamps. Test `/investigate-incident` with the same wrapper; inspect incident, incident_analysis and multi_agent_analysis for each group. Test empty and malformed arrays; record actual HTTP and body status.
5. Use `/soc-analysis` to create two distinct pending requests. Repeat one identical request and compare request IDs. POST separate APPROVED and REJECTED decisions with analyst and reason; GET each record and audit. Verify repeated decisions return conflict, missing ID returns not found, and execution remains NOT_EXECUTED. Check list filters and invalid status. Never point these tests at the original DB.
6. Save actual sanitized evidence and compare with the expected contract. DDoS 100%/1.0 and PortScan 86%/0.86 already passed; rerun if affected. Record failures with exact request, expected, actual and owner.

#### Files to commit on your assigned branch

- `docs/backend_api_validation.md`
- `tests/test_confidence_contract.py`
- `tests/test_investigation_service.py`
- `relevant new regression tests under tests/`
- `changed backend service files only`
- `sanitized examples in S2`

**Acceptance criteria:** All affected regressions and API cases pass or affected handoff is explicitly blocked; original DB unchanged.

**Original scope checklist (retained for traceability):**

- [ ] Check branch, working diff and original SQLite hash; use a unique isolated test DB by patching constructor before importing app. Disable LLM for reproducible baseline.
- [ ] Retest actual DDoS and PortScan samples: direct /predict confidence 100% and 86% respectively, incident and threat confidence 1.0 and 0.86, network_flow routing, MITRE T1498/T1046, risk and recommendation. Compare with prior outputs; investigate deviations rather than editing expected results.
- [ ] Test native Wazuh mapped/unmapped cases, heuristic confidence and risk scaling; use clearly labelled synthetic fixtures until genuine alerts arrive. Verify missing fields, malformed input and preserved event context.
- [ ] Test /correlate-alerts and /investigate-incident with related/unrelated events and timestamps. Check HTTP status AND body status. Test approval creation, rejection, approval, duplicate, repeated decision, missing ID, audit and no execution. Verify original DB unchanged.
- [ ] Run pytest and pip check; record warnings, failures, environment and evidence. Defer nonessential extra tests only with a recorded follow-up.
**Acceptance:** corrected API evidence, no unexpected execution, original database protected; failures resolved or explicitly block affected handoff. Notify Arpith and Joy of verified fields.

### S2 — Publish handoff (2–4 hours)

**Duration:** 2–4 hours. **Prerequisites:** S1 verified results; remote ancestry confirmed.

**Objective and scope:** Publish handoff. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Write gap analysis listing endpoint, data source, known issue, owner, severity and next action. Include native benign fix, real alerts, UI, auth, CORS, LLM and execution limitations.
2. Export current OpenAPI from the actual app and sanitized successful and error responses. Document direct JSON for individual alerts, alerts array for grouped inputs, HTTP 200 body errors, confidence units, approval decision schema and no execution endpoint. Do not copy stale before-fix responses as current.
3. Write setup steps: Python 3.10, venv, pinned requirements, model placement and hash verification, health check, fallback mode, test DB isolation and troubleshooting. Model is distributed privately if required; do not commit it.
4. Review `git status --short`, `git diff --check`, `git diff --stat`, and staged changes. Scan for secrets, raw logs, private data and oversized reachable blobs. Preserve the old local backend branch with oversized history; never merge it.
5. Commit reviewed backend changes and docs. Fetch origin; check `git merge-base --is-ancestor origin/backend HEAD` and remote integration ancestry. Dry-run explicit normal refspec pushes; only advance remote backend if fast-forward and authorized, otherwise open reviewed PR. Verify remote commit with `git ls-remote`.
6. Send each member branch, commit, setup, example paths, contract version and known blockers. Planning documents stay on project/phase2-plans until agreed integration.

#### Files to commit on your assigned branch

- `docs/objective2_gap_analysis.md`
- `docs/API_CONTRACT.md`
- `docs/BACKEND_SETUP.md`
- `docs/TEAM_HANDOFF.md`
- `docs/DATASETS.md (retain)`
- `docs/api_examples/{openapi.json,ddos_request.json,ddos_soc_response.json,portscan_request.json,portscan_soc_response.json,wazuh_alert_request.json,wazuh_soc_response.json,correlation_request.json,correlation_response.json,approval_pending.json,approval_approved.json,approval_rejected.json,approval_audit.json}`
- `add actual error examples`

**Acceptance criteria:** Remote verified commit and reproducible contract; no secrets, database or large model in Git.

**Original scope checklist (retained for traceability):**

- [ ] Write `docs/objective2_gap_analysis.md`, `docs/API_CONTRACT.md`, `docs/BACKEND_SETUP.md`, `docs/TEAM_HANDOFF.md`; retain `docs/DATASETS.md`.
- [ ] Export actual sanitized OpenAPI and request/response examples to `docs/api_examples/`: DDoS, PortScan, native Wazuh (label synthetic if applicable), correlation, approval pending/approved/rejected and audit. Document direct prediction percentages vs normalized incident confidence, top-three units, errors and fallback provenance. Include no persistent incident-list endpoint, no execution endpoint, and current limitations.
- [ ] Review diff, secrets and large reachable blobs; commit corrections and docs. Fetch, verify remote ancestry, dry-run normal explicit refspec push; publish integration branch and advance remote backend only if fast-forward and authorized. Otherwise use PR. Preserve old local backend.
- [ ] Share exact branch, commit, file paths and sample names with all members. Do not claim uploaded before verifying remote.
**Acceptance:** team can retrieve the same version and contract; clean reviewable commit; no secrets or oversized blobs.

### S3 — Isolated team access (2–4 hours)

**Duration:** 2–4 hours. **Prerequisites:** S2 contract; authorized private test network.

**Objective and scope:** Isolated team access. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Add configurable approval DB path with safe default and tests; choose a separate team-test DB. Verify the original DB hash. Document reset of test data only.
2. Establish authenticated/authorized access for shared decisions or keep decision endpoints inaccessible to untrusted callers. A supplied analyst name is not authentication. Agree permitted users and narrow firewall scope; do not expose public service.
3. Confirm actual Tailscale address and connectivity. Agree frontend proxy or narrow CORS origin; test allowed and disallowed origins. Never use wildcard credentials configuration.
4. Start `python -m uvicorn backend.main:app --host <confirmed-private-address> --port 8000` only after isolation and access gates. Set SOC_LLM_ENABLED=false for baseline. Check /health and model metadata.
5. Ask each teammate to run Tailscale ping, TCP reachability and GET /health; record actual results and errors. Share private address directly, not in public Git. Stop service after agreed test window.

#### Files to commit on your assigned branch

- `backend configuration and authorization tests (actual paths documented)`
- `docs/BACKEND_SETUP.md`
- `docs/team_access_validation.md`

**Acceptance criteria:** Authorized teammates can reach intended APIs; test data isolated; unauthorized access prevented.

**Original scope checklist (retained for traceability):**

- [ ] Add explicit configurable test DB path or equivalent isolation; protect original database. Use restricted private Tailscale access, confirm actual bind address and firewall scope. Establish authentication/authorization for shared decision endpoints or keep them isolated from untrusted callers; caller-supplied analyst is not authentication. Configure narrow CORS or frontend proxy. Do not expose publicly.
- [ ] Start backend with `python -m uvicorn backend.main:app` using agreed host/port, model available locally and SOC_LLM_ENABLED=false. Verify health and remote connectivity with each member; document startup/shutdown and reset procedure.
**Acceptance:** authorized teammates reach health and intended APIs, test records isolated, unauthorized access prevented. Notify all members; no credentials in Git.

### S4 — Genuine Wazuh integration (1–2 days; depends on N1/N2)

**Duration:** 1–2 days. **Prerequisites:** N1/N2 genuine samples and S3 access.

**Objective and scope:** Genuine Wazuh integration. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Review provenance, sanitized IDs, timestamp, rule, agent, MITRE and optional data fields with Nithin. Distinguish actual manager alerts from synthetic or replay inputs.
2. Run individual and grouped API tests; compare parser output to source. Check native confidence, benign evidence, unknown labels, missing fields, repeated events and correlation window. Record actual discrepancies.
3. Fix backend only where evidence supports the change. Add focused regression tests, rerun curated suite and update contract/examples. Do not invent missing Wazuh fields.
4. Coordinate a genuine source-to-API-to-dashboard trace with Nithin and Arpith. If no real record is available, document blocker and labelled replay separately.

#### Files to commit on your assigned branch

- `docs/wazuh_backend_validation.md`
- `docs/api_examples/ genuine examples with provenance`
- `affected backend files and tests`

**Acceptance criteria:** One genuine trace or explicit reproducible blocker; fixes covered by tests.

**Original scope checklist (retained for traceability):**

- [ ] Validate original structure and provenance, parser handling, native MITRE, confidence source, benign behavior and related alert correlation. Do not infer benign from absent evidence or treat heuristic confidence as probability.
- [ ] Fix issues with regression tests; share confirmed responses with Arpith and Nithin. Document reproducible blockers if original alerts unavailable.
**Deliverable:** `docs/wazuh_backend_validation.md` and sanitized examples; one genuine alert trace or explicit blocker.

## Week 6 — Decision support (1–2 days)
### S5 — Complete recommendation and approval contract

**Duration:** 1–2 days. **Prerequisites:** S2/S4 evidence; Joy action spec; A4 coordination.

**Objective and scope:** Complete recommendation and approval contract. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Inspect existing response agent and approval service. For each recommendation record evidence, purpose, expected effect, caution and whether it is immediate, investigative or preventive. Avoid assuming all brute force is SSH.
2. Separate recommendation from executable action catalogue. Unknown or insufficient evidence must not automatically become a permitted action. Agree exact scope with Joy.
3. Review SQLite transitions, fingerprint dedup, actor identity, concurrency and validation. Add versioned fields for action ID, permitted target, mode, execution status, verification and rollback as required; preserve current clients.
4. Test pending, rejected, approved, NOT_REQUIRED, duplicate and concurrent decisions; confirm approval never authorizes execution by itself. Publish updated schema and examples to Arpith and Joy.

#### Files to commit on your assigned branch

- `backend/agents/ response agent (confirm actual path)`
- `backend/services/approval_service.py`
- `existing approval routes`
- `tests/`
- `docs/API_CONTRACT.md`
- `docs/response_workflow.md`

**Acceptance criteria:** Contextual recommendations and authoritative decision states agreed; no execution on approval.

**Original scope checklist (retained for traceability):**

- [ ] Review contextual actions, supporting evidence, purpose, expected effect, cautions and insufficient-evidence cases. Correct generic brute-force/SSH assumptions where inappropriate. Distinguish recommendations from executable action catalogue.
- [ ] Review approval persistence, fingerprint, status transitions, actor identity, validation and concurrency. Add permitted action/target, mode, execution result and rollback fields without breaking existing clients; version contract if necessary.
- [ ] Coordinate with Arpith on display and with Joy on feasible RESP-001 scope. Re-run tests and publish updated contract.
**Acceptance:** analyst can inspect and decide; approval never implies execution. Document remaining authorization gaps.

## Week 7 — Controlled response (2–4 days)
### S6 — Executor and audit

**Duration:** 2–4 days. **Prerequisites:** J1 safety review, S5 contract, explicit lab authorization for real mode.

**Objective and scope:** Executor and audit. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Agree one action with Joy, exact authorized target and recovery method. If supported interface, targeted state handling or safety approval is absent, implement simulation only. Do not enable new firewall services or execute arbitrary model output.
2. Define a separate execution request linked to a persisted approved recommendation. Require authenticated authorized actor, explicit confirmation, allowlisted action/target and atomic duplicate prevention. Fail closed for missing, rejected, pending or out-of-scope input.
3. Implement bounded timeout and explicit mode/status; distinguish requested, running, succeeded, failed and simulated outcomes. Record action identity, timestamps, error, verification and rollback independently. Do not report success from HTTP status alone.
4. Implement recovery/expiry policy with Joy. No global firewall state reset. For simulation, record simulated verification separately from physical network evidence.
5. Test validation, authorization, repeated requests, concurrency, failure, timeout and rollback using mocks/simulation first. Real test only after agreed safety gate. Publish contract before A5 starts.

#### Files to commit on your assigned branch

- `backend execution service/routes and tests (agree filenames before implementation)`
- `docs/response_execution_contract.md`
- `docs/response_safety_tests.md`
- `docs/API_CONTRACT.md`

**Acceptance criteria:** Controlled simulation or authorized scoped real action with audit, truthful status and recovery.

**Original scope checklist (retained for traceability):**

- [ ] Agree with Joy on one permitted lab action and safe interface; use simulation if real integration is unavailable or unsafe. Manual evidence alone does not establish automation.
- [ ] Implement separate execution operation with authenticated authorized analyst, explicit approval, allowlisted action and exact lab target, input validation, atomic duplicate protection and fail-closed behavior. Never execute arbitrary model output or shell commands.
- [ ] Track mode, pending/running/succeeded/failed/simulated status, timestamps, error, verification and rollback separately. Add bounded timeouts, expiry/recovery and unique action identity. No global firewall state reset in automated path.
- [ ] Test missing/out-of-scope input, unapproved/rejected action, repeated execution, failure/timeout, simulation and rollback. Real execution only after agreed lab authorization and Joy's safety gate.
**Acceptance:** controlled simulation or safe real action with truthful result, traceable audit and recovery. Publish contract before Arpith integrates controls.

### S7 — Joint end-to-end (1 day)

**Duration:** 1 day. **Prerequisites:** S6, A5, N5 and J3 ready or documented simulation fallback.

**Objective and scope:** Joint end-to-end. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Agree scenario ID, test window, owners and mode. Record source alert and provenance; use replay only with explicit label.
2. Trace alert through backend and dashboard. Reject first request and verify no action. Create separate approved request; explicitly initiate agreed execution/simulation.
3. Joy independently checks result and recovery; Arpith compares UI and audit; Nithin confirms alert receipt. Record mismatches and stop unsafe tests.
4. Compile one chronological report with alert, request/action IDs, timestamps, expected/actual result, evidence paths and issues. Retest fixes before sign-off.

#### Files to commit on your assigned branch

- `docs/end_to_end_test_results.md`
- `docs/evidence/end_to_end/ sanitized evidence`

**Acceptance criteria:** All applicable stages traceable; pending stages and mode clearly stated.

**Original scope checklist (retained for traceability):**

- [ ] Coordinate Nithin's event, backend trace, Arpith's display, rejection/no execution, separate approved request, controlled execution/simulation, Joy's independent verification and rollback, dashboard/audit reconciliation. Use separate requests because decisions are terminal. Save evidence in `docs/end_to_end_test_results.md`.

## Week 8 — Evaluation and release (2–3 days)
### S8 — Regression and metrics

**Duration:** 2–3 days. **Prerequisites:** Integrated candidate release; all evidence owners available.

**Objective and scope:** Regression and metrics. Follow the existing scope below; do not duplicate another owner’s implementation.

#### Detailed execution steps

1. Run curated pytest, dependency check and reviewed legacy API tests; record environment, model hash, test counts and failures. Revalidate Objective 1 and Objective 2; test real LLM separately if feasible, otherwise retain limitation.
2. Measure attempted/processed alerts, passed/attempted scenarios, latency sample size/median/p95, reviewed MITRE and recommendation correctness, and response counts by mode. Save raw sanitized measurements and calculation method. Compare manual vs assisted only with matched tasks and conditions.
3. Update architecture, API, setup, limitations and dataset notes. Review teammate PRs, resolve conflicts with owners and run fresh release smoke test. Agree release tag and demo order; do not claim untested automation or efficiency.
4. Confirm supervisor submission requirements and prepare final evidence. Weeks 9–10 only for blockers and defects.

#### Files to commit on your assigned branch

- `docs/evaluation_results.md`
- `docs/evaluation_measurements.csv`
- `docs/architecture.md`
- `docs/final_limitations.md`
- `docs/regression_results.md`
- `updated setup/API docs`

**Acceptance criteria:** Reproducible reviewed release, actual metrics, honest limitations and final demo.

**Original scope checklist (retained for traceability):**

- [ ] Finish deferred permanent tests for investigation, alert prediction, graph and ML contracts; review legacy scripts and confidence assumptions. Run curated pytest suite and explicitly configured legacy API tests; do not blindly collect legacy scripts.
- [ ] Revalidate Objective 1 network-flow model, Wazuh parsing, correlation, risk, MITRE, fallback and approval/execution. Record model hash, dataset, environment and test counts. Real Ollama inference remains unverified unless separately tested.
- [ ] Measure ingestion success (successful/attempted), scenario completion (passed/attempted), latency (sample size, median and p95), reviewed mapping/recommendation correctness and execution outcomes by mode. Compare manual vs assisted time only with matched tasks and conditions; no unsupported efficiency claims.
- [ ] Publish `docs/evaluation_results.md`, `docs/architecture.md`, `docs/final_limitations.md`, final setup/API docs and regression evidence. Review teammate PRs, run integrated release smoke test, tag agreed release and coordinate demonstration.
**Acceptance:** reproducible release, documented limitations, all master gates accepted or explicitly agreed contingency. Weeks 9–10: resolve blockers only, no scope creep.

## Coordination checkpoints
After S1/S2: Arpith contract review, Nithin sample status, Joy prerequisites. After S3: each teammate connectivity. After S4: genuine trace with Nithin/Arpith. After S5: UI approval review. Before S6 real action: Joy safety sign-off. After S7: all four evidence review. After S8: final release and submission sign-off.

## Working rules and reporting
Repository: https://github.com/siriv-6/AI-SOC-Copilot. Work on the assigned branch; submit reviewed pull requests rather than pushing to another member’s branch. Never commit credentials, private logs, firewall backups, approval databases, model binaries or virtual environments. Sanitize evidence while preserving structure and consistent identifiers. Mark synthetic data and replays explicitly.

At each task completion, report: task ID, status (NOT STARTED / IN PROGRESS / BLOCKED / READY FOR REVIEW / ACCEPTED), commit hash, file paths, test results, evidence, blocker and next dependency. A file existing is not proof of a passing test. Estimates below are focused working time, not deadlines; waiting for dependencies is additional. Week labels retain the original plan, not calendar dates.

## GitHub upload procedure — every task

Assigned branch: `integration/arpith-agents-clean`. Run from your repository root. If the branch differs or worktree has unrelated changes, stop and coordinate before switching. Do not use `git add .`, force push, or merge another member’s branch.

```powershell
git status --short
git branch --show-current
git fetch origin
git log -1 --oneline origin/integration/arpith-agents-clean
```

Stage only the task deliverables listed above, using actual existing paths. Example (replace placeholder with the actual path; do not paste angle brackets literally):

```powershell
git add -- "PATH_TO_REVIEWED_FILE"
git diff --cached --stat
git diff --cached --check
git diff --cached
git status --short
git commit -m "Complete TASK-ID: short description"
git push origin HEAD:refs/heads/integration/arpith-agents-clean
git ls-remote origin refs/heads/integration/arpith-agents-clean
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

- [ ] S1: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] S2: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] S3: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] S4: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] S5: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] S6: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] S7: deliverables committed, evidence reviewed, acceptance met or blocker agreed.
- [ ] S8: deliverables committed, evidence reviewed, acceptance met or blocker agreed.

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
