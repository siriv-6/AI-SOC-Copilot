# Siri — Backend, ML and integration

**AI-SOC Copilot | Phase II completion plan | Baseline: 19 December 2026**

## Starting position
Team member; lead backend and technical evaluation. Current branch `integration/arpith-agents-clean`, local commit `ced9447`; remote integration branch `5a2d0e5`, remote backend `e3aeb69`. Five production corrections, pytest.ini and confidence tests remain uncommitted. 201 tests passed with one dependency deprecation warning. Corrected full API retest is pending. Old local backend contains oversized historical blobs; do not merge or force-push it. Ollama CPU inference timed out; labelled deterministic fallback is available. Approval is implemented but execution is not authorized or performed. Real alert, UI and execution acceptance remain open.

## Week 5 — Handoff and real-alert integration
### S1 — Essential API verification (3–5 hours; start now)
- [ ] Check branch, working diff and original SQLite hash; use a unique isolated test DB by patching constructor before importing app. Disable LLM for reproducible baseline.
- [ ] Retest actual DDoS and PortScan samples: direct /predict confidence 100% and 86% respectively, incident and threat confidence 1.0 and 0.86, network_flow routing, MITRE T1498/T1046, risk and recommendation. Compare with prior outputs; investigate deviations rather than editing expected results.
- [ ] Test native Wazuh mapped/unmapped cases, heuristic confidence and risk scaling; use clearly labelled synthetic fixtures until genuine alerts arrive. Verify missing fields, malformed input and preserved event context.
- [ ] Test /correlate-alerts and /investigate-incident with related/unrelated events and timestamps. Check HTTP status AND body status. Test approval creation, rejection, approval, duplicate, repeated decision, missing ID, audit and no execution. Verify original DB unchanged.
- [ ] Run pytest and pip check; record warnings, failures, environment and evidence. Defer nonessential extra tests only with a recorded follow-up.
**Acceptance:** corrected API evidence, no unexpected execution, original database protected; failures resolved or explicitly block affected handoff. Notify Arpith and Joy of verified fields.

### S2 — Publish handoff (2–4 hours)
- [ ] Write `docs/objective2_gap_analysis.md`, `docs/API_CONTRACT.md`, `docs/BACKEND_SETUP.md`, `docs/TEAM_HANDOFF.md`; retain `docs/DATASETS.md`.
- [ ] Export actual sanitized OpenAPI and request/response examples to `docs/api_examples/`: DDoS, PortScan, native Wazuh (label synthetic if applicable), correlation, approval pending/approved/rejected and audit. Document direct prediction percentages vs normalized incident confidence, top-three units, errors and fallback provenance. Include no persistent incident-list endpoint, no execution endpoint, and current limitations.
- [ ] Review diff, secrets and large reachable blobs; commit corrections and docs. Fetch, verify remote ancestry, dry-run normal explicit refspec push; publish integration branch and advance remote backend only if fast-forward and authorized. Otherwise use PR. Preserve old local backend.
- [ ] Share exact branch, commit, file paths and sample names with all members. Do not claim uploaded before verifying remote.
**Acceptance:** team can retrieve the same version and contract; clean reviewable commit; no secrets or oversized blobs.

### S3 — Isolated team access (2–4 hours)
- [ ] Add explicit configurable test DB path or equivalent isolation; protect original database. Use restricted private Tailscale access, confirm actual bind address and firewall scope. Establish authentication/authorization for shared decision endpoints or keep them isolated from untrusted callers; caller-supplied analyst is not authentication. Configure narrow CORS or frontend proxy. Do not expose publicly.
- [ ] Start backend with `python -m uvicorn backend.main:app` using agreed host/port, model available locally and SOC_LLM_ENABLED=false. Verify health and remote connectivity with each member; document startup/shutdown and reset procedure.
**Acceptance:** authorized teammates reach health and intended APIs, test records isolated, unauthorized access prevented. Notify all members; no credentials in Git.

### S4 — Genuine Wazuh integration (1–2 days; depends on N1/N2)
- [ ] Validate original structure and provenance, parser handling, native MITRE, confidence source, benign behavior and related alert correlation. Do not infer benign from absent evidence or treat heuristic confidence as probability.
- [ ] Fix issues with regression tests; share confirmed responses with Arpith and Nithin. Document reproducible blockers if original alerts unavailable.
**Deliverable:** `docs/wazuh_backend_validation.md` and sanitized examples; one genuine alert trace or explicit blocker.

## Week 6 — Decision support (1–2 days)
### S5 — Complete recommendation and approval contract
- [ ] Review contextual actions, supporting evidence, purpose, expected effect, cautions and insufficient-evidence cases. Correct generic brute-force/SSH assumptions where inappropriate. Distinguish recommendations from executable action catalogue.
- [ ] Review approval persistence, fingerprint, status transitions, actor identity, validation and concurrency. Add permitted action/target, mode, execution result and rollback fields without breaking existing clients; version contract if necessary.
- [ ] Coordinate with Arpith on display and with Joy on feasible RESP-001 scope. Re-run tests and publish updated contract.
**Acceptance:** analyst can inspect and decide; approval never implies execution. Document remaining authorization gaps.

## Week 7 — Controlled response (2–4 days)
### S6 — Executor and audit
- [ ] Agree with Joy on one permitted lab action and safe interface; use simulation if real integration is unavailable or unsafe. Manual evidence alone does not establish automation.
- [ ] Implement separate execution operation with authenticated authorized analyst, explicit approval, allowlisted action and exact lab target, input validation, atomic duplicate protection and fail-closed behavior. Never execute arbitrary model output or shell commands.
- [ ] Track mode, pending/running/succeeded/failed/simulated status, timestamps, error, verification and rollback separately. Add bounded timeouts, expiry/recovery and unique action identity. No global firewall state reset in automated path.
- [ ] Test missing/out-of-scope input, unapproved/rejected action, repeated execution, failure/timeout, simulation and rollback. Real execution only after agreed lab authorization and Joy's safety gate.
**Acceptance:** controlled simulation or safe real action with truthful result, traceable audit and recovery. Publish contract before Arpith integrates controls.

### S7 — Joint end-to-end (1 day)
- [ ] Coordinate Nithin's event, backend trace, Arpith's display, rejection/no execution, separate approved request, controlled execution/simulation, Joy's independent verification and rollback, dashboard/audit reconciliation. Use separate requests because decisions are terminal. Save evidence in `docs/end_to_end_test_results.md`.

## Week 8 — Evaluation and release (2–3 days)
### S8 — Regression and metrics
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
