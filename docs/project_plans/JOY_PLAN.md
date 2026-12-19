# Joy — Response infrastructure and independent validation

**AI-SOC Copilot | Phase II completion plan | Baseline: 19 December 2026**

## Starting position
Team member; branch `joy-infrastructure` (ac7b369), folder `infrastructure/response/`. Nine documents and twelve screenshot filenames located. Manual RESP-001 block and rollback reported PASS; screenshots not independently reviewed. Task 3 provisionally accepted, Task 4 integrated stages pending. Do not repeat completed manual work without reason. Lab uses pfSense 2.7.2, dedicated Kali source 192.168.10.20 and SIEM SSH destination 192.168.20.10 TCP/22; confirm still current.

## Week 5 — Safety and evidence (1–2 days; start now)
### J1 — Resolve review findings
- [ ] Confirm lab availability, authorized scope and manager address with Nithin. Recover sanitized original rule 2502 alert 1793783491.50400 if available; agree scenario ID (proposed SC-RESP-001).
- [ ] Provide existing screenshot evidence for independent review, clarify baseline timestamps 09:39:52 vs 09:44:48 UTC, missing SERVER rules and Wazuh dashboard evidence. Verify availability of services rather than inferring it from rule scope.
- [ ] Review global state reset risk; document a supported targeted approach or blocker. Specify unique rule identity, maximum duration/expiry, recovery and verification requirements. Investigate supported authenticated programmatic interface only; do not install/enable new services or execute new firewall changes without joint authorization.
- [ ] Update existing `response_action_spec.md`, `rollback_procedure.md`, `response_capability_audit.md` and `response_test_results.md`. Record any unavailable evidence honestly.
**Acceptance:** Siri reviews evidence and safe scope; no global reset in proposed automation, or real automation blocked. No credentials or backups in repo.

## Week 6 — Approval validation (half–1 day; S2/S3 required)
### J2 — Test current approval-only workflow
- [ ] Use Siri's confirmed API contract and isolated test DB. Test valid recommendation, missing input, pending/no execution, rejection/no execution, approval recorded but NOT_EXECUTED, duplicate request, repeated decision and audit retrieval. Use separate requests for approval and rejection.
- [ ] Update `response_validation_matrix.md` and `response_test_results.md` with request IDs, expected/actual statuses, sanitized responses and evidence. Do not mark target allowlist or execution tests PASS until implemented.
- [ ] Coordinate dashboard status checks with Arpith when A4 ready.
**Acceptance:** recorded decisions and audit match actual results; no firewall change caused by approval.

## Week 7 — Controlled response validation (1–2 days; S6 required)
### J3 — Independent verification
- [ ] Review Siri's executor or simulation contract, exact allowed target, approval enforcement, timeout, duplicate protection and recovery. Agree test window, authorization and stop conditions. If interface or safety gate unavailable, validate clearly labelled simulation; do not claim actual block.
- [ ] Test missing/out-of-scope input, unapproved/rejected requests, execution failure, approved permitted action, duplicate handling and rollback. For authorized real lab action only, independently verify baseline, effect and restored connectivity; verify unrelated services remain available. Stop if unexpected disruption; follow agreed recovery. Do not reset entire firewall state table as an automated step.
- [ ] Compare backend audit and Arpith's UI with independent evidence. Simulation verifies simulated outcome only, not physical network state. Record verification and rollback separately.
- [ ] Update `integrated_response_test_results.md`, `response_validation_matrix.md`, `response_test_results.md` and evidence folder. Keep manual historical PASS separate from integrated run.
**Acceptance:** truthful mode/status, scoped action, independent verification, recovery and audit reconciliation; blockers documented.
### J4 — Joint demonstration (half day)
- [ ] Coordinate Nithin's alert, Siri's decision/execution and Arpith's UI. Confirm rejected request has no effect and approved separate request follows agreed mode. Contribute evidence to `docs/end_to_end_test_results.md`.

## Week 8 — Final response evidence (half–1 day)
### J5 — Close response workstream
- [ ] Reconcile issue log, test counts, failures, mode, verification and rollback evidence. Update existing response docs and `infrastructure/response/final_response_validation.md`. Provide reproducible manual recovery instructions and limitations. Review PR with Siri; assist final demo.
**Acceptance:** all applicable cases evidenced, pending cases explained, no false claim of automation. Weeks 9–10: resolve safety or verification blockers only.

## Dependencies
J1 starts now. J2 waits for Siri's isolated API; dashboard checks wait for Arpith. J3 real action requires explicit lab authorization, safe interface and agreed rollback; simulation is permitted by original plan. Siri owns executor implementation; do not create a second response API.

## Working rules and reporting
Repository: https://github.com/siriv-6/AI-SOC-Copilot. Work on the assigned branch; submit reviewed pull requests rather than pushing to another member’s branch. Never commit credentials, private logs, firewall backups, approval databases, model binaries or virtual environments. Sanitize evidence while preserving structure and consistent identifiers. Mark synthetic data and replays explicitly.

At each task completion, report: task ID, status (NOT STARTED / IN PROGRESS / BLOCKED / READY FOR REVIEW / ACCEPTED), commit hash, file paths, test results, evidence, blocker and next dependency. A file existing is not proof of a passing test. Estimates below are focused working time, not deadlines; waiting for dependencies is additional. Week labels retain the original plan, not calendar dates.
