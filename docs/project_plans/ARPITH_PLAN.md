# Arpith — AI agents and analyst dashboard

**AI-SOC Copilot | Phase II completion plan | Baseline: 19 December 2026**

## Starting position
Team member; branch `arpith_AI_Explainable` (remote 4be5be7). Phase II not started as reported by Siri. Existing agent workflow has been integrated into Siri's backend; do not rebuild it. Existing dashboard code and frontend technology are not yet confirmed. First confirm their location and stack with Siri; agree a frontend folder (proposed `frontend/`).

## Week 5 — Agent audit and dashboard (2–3 days)
### A1 — Start immediately (half day)
- [ ] Report frontend stack, existing code, startup commands and blockers. Inspect existing agents and LangGraph when Siri publishes corrected backend; map Threat Hunter, MITRE, explanation and Response Planner outputs. Document fallback provenance, confidence units and native mapping preservation.
- [ ] Create `docs/agent_integration_map.md`: entry point, input/output mapping, missing fields, error states and integration fixes. Do not duplicate backend logic.
### A2 — Dashboard foundation (1–2 days; mock first)
- [ ] Build overview, alert JSON submission/replay, incident detail, investigation, risk/confidence, MITRE, threat analysis, explanation, recommendations, approval and audit sections. Label mock data clearly; no fabricated live statistics. No persistent incident-list API currently; use session results initially.
- [ ] Add loading, empty, error, missing-field and success states. Provide reproducible frontend setup and dependency lockfile; agree folder with Siri.
### A3 — Live API integration (1 day; S2/S3 required)
- [ ] Use published `docs/API_CONTRACT.md`, `docs/api_examples/`, `docs/BACKEND_SETUP.md`. Connect GET /health, POST /analyze-alert, /correlate-alerts, /investigate-incident and /soc-analysis. Individual alerts are direct JSON; grouped alerts use alerts array. Handle HTTP 200 with body status error, 4xx/5xx and timeouts.
- [ ] Map incident_analysis and multi_agent_analysis fields, approval_request; distinguish normalized confidence from percent. Preserve original alert ID, timestamp, host and source. Do not invent missing data.
- [ ] Coordinate with Nithin for genuine alert trace; record actual response and matching UI evidence in `docs/dashboard_integration_results.md` or reproducible blocker.
**Acceptance:** one genuine alert trace or documented blocker; no mock data presented as real; agent contract agreed.

## Week 6 — Analyst decision support (2 days)
### A4 — Recommendation and approval UI
- [ ] Display evidence, explanation, MITRE, immediate/investigation/containment/prevention actions and cautions. Show missing evidence honestly. Connect GET /approval-requests, GET /approval-requests/{request_id}, POST /approval-requests/{request_id}/decision, GET /approval-requests/{request_id}/audit using confirmed schema.
- [ ] Require explicit analyst decision and reason; prevent duplicate submissions while processing; refresh authoritative record. Show PENDING, APPROVED, REJECTED, NOT_REQUIRED and NOT_EXECUTED separately. Approval is not execution; do not enable execution controls before S6.
- [ ] Test success, rejection, conflicts, missing records, failed agent responses and fallback display. Record `docs/ui_decision_tests.md`.
**Acceptance:** analyst can inspect and decide; dashboard agrees with persisted backend status.

## Week 7 — Response controls (1–2 days)
### A5 — Execution result UI (depends on S6)
- [ ] Integrate only confirmed execution contract, with explicit confirmation, processing lockout, authorization errors and real vs simulated labels. Display actual result, failure, verification and rollback independently. Never infer success from approval or HTTP 200.
- [ ] Show audit trail and refresh after execution. Test rejected/no execution, approved/simulation or authorized real execution, failure and duplicate handling with Joy.
### A6 — Joint trace (half–1 day)
- [ ] Join Nithin/Siri/Joy scenario; capture original alert, investigation, rejection, separate approval, execution result, verification and rollback UI. Contribute to `docs/end_to_end_test_results.md`.
**Acceptance:** displayed states match backend and independent evidence; pending features labelled unavailable.

## Week 8 — UI stabilization and demo (2 days)
### A7 — Final validation
- [ ] Test full flow, repeated submissions, missing data, loading/errors, stale state, backend unavailable and recovery. Remove misleading placeholders. Document UI tests and screenshots under `docs/ui_evidence/` (sanitized).
- [ ] Publish `docs/ui_regression_results.md`, `docs/demo_checklist.md` and frontend setup instructions. Prepare live scenario and labelled saved-alert replay fallback. Coordinate release commit with Siri; test fresh setup and final demonstration.
**Acceptance:** reproducible UI, actual data, complete status presentation and reviewed PR. Weeks 9–10 only for defects and contingency.

## Handoffs
Siri supplies API contract, examples and authorized test access; Nithin supplies real alert evidence; Joy supplies response verification. Send A1 status immediately; notify Siri at A3/A4/A5 completion and report blockers without waiting for the next week.

## Working rules and reporting
Repository: https://github.com/siriv-6/AI-SOC-Copilot. Work on the assigned branch; submit reviewed pull requests rather than pushing to another member’s branch. Never commit credentials, private logs, firewall backups, approval databases, model binaries or virtual environments. Sanitize evidence while preserving structure and consistent identifiers. Mark synthetic data and replays explicitly.

At each task completion, report: task ID, status (NOT STARTED / IN PROGRESS / BLOCKED / READY FOR REVIEW / ACCEPTED), commit hash, file paths, test results, evidence, blocker and next dependency. A file existing is not proof of a passing test. Estimates below are focused working time, not deadlines; waiting for dependencies is additional. Week labels retain the original plan, not calendar dates.
