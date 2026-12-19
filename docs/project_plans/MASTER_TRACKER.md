# Master project completion and integration tracker

**AI-SOC Copilot | Phase II completion plan | Baseline: 19 December 2026**

## Baseline and purpose
Original Phase II objective: interactive AI-assisted decision support and automated response to support analyst investigation, mitigation recommendations and SOC efficiency. Source: Phase II Project Implementation (Weeks 5–8, optional 9–10), Week 5 Plan, Joy's nine response documents, Nithin's six files, and Siri's reported Git/test checkpoints. This is a proposed updated plan, not a claim that new work is complete.

## Ownership and branch policy
| Owner | Branch | Workstream |
|---|---|---|
| Siri | integration/arpith-agents-clean; publish backend after review | Backend, ML, executor, evaluation |
| Arpith | arpith_AI_Explainable | Agent/UI integration |
| Nithin | nithin-infrastructure | Wazuh and alert evidence |
| Joy | joy-infrastructure | Response safety and verification |

Old local backend must not be merged because of oversized history. Review PRs; no force push. Confirm latest branch state before integration. Proposed repository home for these five documents: `docs/project_plans/` on project/phase2-plans; integration only after review.

## Milestone gates (all open until evidence accepted)
| Gate | Owner / tasks | Current evidence | Acceptance |
|---|---|---|---|
| G1 Backend and agent audit | S1–S2, A1 | 247 tests; DDoS/PortScan API passed; native benign issue open | Verified API, contract, agent map, published commit |
| G2 Genuine alert and dashboard | N1–N4, S3–S4, A2–A3 | Synthetic fixtures only; UI pending | Genuine trace or reproducible blocker |
| G3 Contextual recommendations | S5, A4 | Backend implemented; contract review pending | Evidence, effects, cautions, UI mapping |
| G4 Analyst decisions | S5, A4, J2 | Approval/audit implemented | UI and API decisions match, no execution |
| G5 Controlled execution | S6, J1/J3, A5 | Manual PASS reported | Safe real action or labelled simulation |
| G6 Audit and rollback | S6, J3, A5 | Approval audit only; manual rollback reported | Execution/verification/recovery records |
| G7 Joint end-to-end | S7, A6, N5, J4 | Pending | Trace and evidence for rejected and approved paths |
| G8 Objective 1 regression | S8 | 247 curated tests passed; full release regression pending | Model/API/legacy tests or documented failures |
| G9 Evaluation | S8, N6, J5, A7 | Pending | Actual metrics, conditions, limitations |
| G10 Release and demo | All | Pending | Reproducible release, demo, final docs |

## Parallel schedule and dependency gates
| Window | Siri | Arpith | Nithin | Joy |
|---|---|---|---|---|
| Start now | S1/S2 | A1/A2 | N1/N2 | J1 |
| Week 5 integration | S3/S4 | A3 | N3 | Prepare J2 |
| Week 6 | S5 | A4 | N4 | J2 |
| Week 7 | S6/S7 | A5/A6 | N5 | J3/J4 |
| Week 8 | S8 | A7 | N6 | J5 |

Week labels are original milestones, not fixed dates. Work can overlap. Estimated focused effort: Siri 8–14 working days, Arpith 7–10, Nithin 4–7, Joy 4–6; estimates depend on availability and blockers, not commitments. Weeks 9–10 reserved for defects. No new unrelated features.

## Shared handoff register
| Resource | Producer | Consumers | Proposed repository location / status |
|---|---|---|---|
| Plans and tracker | Siri | All | docs/project_plans/ — published on project/phase2-plans at 4ad05fad; detailed revision pending publication |
| Gap analysis | Siri | All | docs/objective2_gap_analysis.md — pending |
| API contract | Siri | All | docs/API_CONTRACT.md — pending |
| Setup and handoff | Siri | All | docs/BACKEND_SETUP.md; docs/TEAM_HANDOFF.md — pending |
| API examples | Siri | All | docs/api_examples/ — pending corrected runs |
| Dataset notes | Siri | All | docs/DATASETS.md — existing locally |
| Genuine alert records | Nithin/Joy | Siri/Arpith | soc infrastructure/test_data/genuine/ — proposed, pending |
| Agent map and UI results | Arpith | All | docs/agent_integration_map.md; docs/dashboard_integration_results.md — pending |
| Response specs and evidence | Joy | Siri/Arpith | infrastructure/response/ — existing, review corrections pending |
| End-to-end and evaluation | All/Siri | All | docs/end_to_end_test_results.md; docs/evaluation_results.md — pending |

Private access details shared directly, not in public docs; model distributed privately only if local inference needed. Tailscale access requires confirmed IP, restricted network, isolated DB and appropriate authorization; current backend has no app authentication or CORS configuration.

## Coordination reminders for Siri
- After S1: ask Arpith for stack/status, Nithin for genuine alerts, Joy for lab safety findings.
- After S2: send verified branch/commit and exact file paths to all; ask each to confirm retrieval.
- After S3: check each member's connectivity and test access; stop shared testing if isolation fails.
- After S4/A3: compare original alert, backend and dashboard together; assign defects.
- After S5/A4/J2: review approval states and audit together; confirm no execution.
- Before S6/J3: agree real vs simulation, authorization, scope, rollback and stop criteria.
- After S7: collect all evidence and resolve mismatches before final evaluation.
- Before release: verify PRs, regression, demo, report and limitations with all four.

Use this check-in template at every milestone: date | member | task ID | status | commit | evidence path | blocker | next owner | agreed next check. Siri maintains tracker; assistant can prompt during active chats but cannot monitor GitHub or send background reminders without an available scheduled workflow.

## Initial issue register
| ID | Priority | Owner | Blocker / next action |
|---|---|---|---|
| I01 | P0 | Siri | Benign native classification, remaining API retests and publish S1/S2 |
| I02 | P0 | Siri | Shared test isolation/auth/CORS S3 |
| I03 | P0 | Nithin | Genuine alerts and manager connectivity N1/N2 |
| I04 | P0 | Arpith | Confirm frontend and start A1/A2 |
| I05 | P0 | Joy/Siri | Safe execution interface, global reset, expiry J1/S6 |
| I06 | P1 | Joy/Nithin | Topology discrepancy and common scenario |
| I07 | P1 | Siri | Deferred regression and real LLM limitation |
| I08 | P1 | Joy | Screenshot review and baseline discrepancy |

## Joint demonstration and final acceptance
1. Authorized event or labelled replay; preserve original alert and provenance.
2. Backend analysis, correlation where applicable, threat/MITRE/risk/explanation and recommendation.
3. Dashboard shows matching incident; reject one request and verify no execution.
4. Approve a separate permitted request; explicitly initiate controlled execution or simulation.
5. Verify outcome independently, recover/rollback as applicable, reconcile audit and UI.
6. Record test mode, timestamps, results and limitations. Measure ingestion success, scenario pass rate, latency, reviewed correctness and response outcomes; compare manual/assisted time only with fair measured conditions.
7. Final report, architecture, setup, API, datasets/model provenance, tests, limitations, screenshots, demo checklist and reviewed release commit. Confirm institutional submission requirements with supervisor (not supplied).

## Sign-off checklist
- [ ] G1–G10 reviewed with evidence or explicit agreed exception.
- [ ] Objective 1 retained; Objective 2 decision support demonstrated.
- [ ] Real action or labelled simulation accurately described; no false automation claim.
- [ ] All four members' work reviewed and integrated; contribution evidence retained.
- [ ] Clean reproducible release and final demonstration; supervisor requirements confirmed.
- [ ] Siri confirms project complete.

## Working rules and reporting
Repository: https://github.com/siriv-6/AI-SOC-Copilot. Work on the assigned branch; submit reviewed pull requests rather than pushing to another member’s branch. Never commit credentials, private logs, firewall backups, approval databases, model binaries or virtual environments. Sanitize evidence while preserving structure and consistent identifiers. Mark synthetic data and replays explicitly.

At each task completion, report: task ID, status (NOT STARTED / IN PROGRESS / BLOCKED / READY FOR REVIEW / ACCEPTED), commit hash, file paths, test results, evidence, blocker and next dependency. A file existing is not proof of a passing test. Estimates below are focused working time, not deadlines; waiting for dependencies is additional. Week labels retain the original plan, not calendar dates.

## Detailed task register — 19 December end-of-day baseline

| Task | Owner | Prerequisite | Status | Primary deliverables |
|---|---|---|---|---|
| S1 | Siri | Existing venv, trained model and isolated TestClient scripts. | IN PROGRESS — 247 tests, DDoS/PortScan passed; native benign open | docs/backend_api_validation.md; tests/test_confidence_contract.py; tests/test_investigation_service.py; relevant new regression tests under tests/; changed backend service files only; sanitized examples in S2 |
| S2 | Siri | S1 verified results; remote ancestry confirmed. | PENDING | docs/objective2_gap_analysis.md; docs/API_CONTRACT.md; docs/BACKEND_SETUP.md; docs/TEAM_HANDOFF.md; docs/DATASETS.md (retain); docs/api_examples/{openapi.json,ddos_request.json,ddos_soc_response.json,portscan_request.json,portscan_soc_response.json,wazuh_alert_request.json,wazuh_soc_response.json,correlation_request.json,correlation_response.json,approval_pending.json,approval_approved.json,approval_rejected.json,approval_audit.json}; add actual error examples |
| S3 | Siri | S2 contract; authorized private test network. | PENDING | backend configuration and authorization tests (actual paths documented); docs/BACKEND_SETUP.md; docs/team_access_validation.md |
| S4 | Siri | N1/N2 genuine samples and S3 access. | PENDING | docs/wazuh_backend_validation.md; docs/api_examples/ genuine examples with provenance; affected backend files and tests |
| S5 | Siri | S2/S4 evidence; Joy action spec; A4 coordination. | PENDING | backend/agents/ response agent (confirm actual path); backend/services/approval_service.py; existing approval routes; tests/; docs/API_CONTRACT.md; docs/response_workflow.md |
| S6 | Siri | J1 safety review, S5 contract, explicit lab authorization for real mode. | PENDING | backend execution service/routes and tests (agree filenames before implementation); docs/response_execution_contract.md; docs/response_safety_tests.md; docs/API_CONTRACT.md |
| S7 | Siri | S6, A5, N5 and J3 ready or documented simulation fallback. | PENDING | docs/end_to_end_test_results.md; docs/evidence/end_to_end/ sanitized evidence |
| S8 | Siri | Integrated candidate release; all evidence owners available. | PENDING | docs/evaluation_results.md; docs/evaluation_measurements.csv; docs/architecture.md; docs/final_limitations.md; docs/regression_results.md; updated setup/API docs |
| A1 | Arpith | Existing branch and corrected backend contract when published. | AWAITING MEMBER UPDATE | docs/agent_integration_map.md; docs/frontend_setup.md (initial) |
| A2 | Arpith | A1 stack agreement; mock fixtures allowed. | AWAITING MEMBER UPDATE | Existing frontend source and lockfile (actual folder confirmed in A1); docs/frontend_setup.md; docs/ui_evidence/A2/; docs/ui_mock_test_results.md |
| A3 | Arpith | S2/S3 contract and authorized test access. | PENDING | Existing frontend API client and views; docs/dashboard_integration_results.md; docs/ui_evidence/A3/ |
| A4 | Arpith | S5 decision contract; A3 live integration. | PENDING | Frontend decision components/tests; docs/ui_decision_tests.md; docs/ui_evidence/A4/ |
| A5 | Arpith | S6 execution contract and J3 test agreement. | PENDING | Frontend execution/audit components and tests; docs/ui_execution_tests.md; docs/ui_evidence/A5/ |
| A6 | Arpith | S7 joint run. | PENDING | docs/ui_evidence/A6/; docs/ui_joint_trace.md; contribution to Siri’s end_to_end_test_results.md |
| A7 | Arpith | A6 results and candidate release. | PENDING | docs/ui_regression_results.md; docs/demo_checklist.md; docs/frontend_setup.md; docs/ui_evidence/final/; frontend code/tests |
| N1 | Nithin | Access to existing lab; no topology changes without agreement. | AWAITING MEMBER UPDATE | soc infrastructure/wazuh_ingestion_validation.md; infrastructure/wazuh_agents/evidence/ updated sanitized evidence; existing agent setup/config docs if changed |
| N2 | Nithin | N1 or access to archived genuine alerts. | AWAITING MEMBER UPDATE | soc infrastructure/test_data/genuine/ssh_failed_auth.json; repeated_ssh_failures.json (array); benign_activity.json only if genuine alert exists; additional_alert.json; provenance.md; soc infrastructure/test_data/test_scenarios.md; soc infrastructure/test_data/alert_field_quality.md; sanitized evidence |
| N3 | Nithin | S2/S3 confirmed API and test window. | PENDING | soc infrastructure/integration/week5_dashboard_integration_test_results.md; soc infrastructure/integration/api_evidence/ sanitized request/response files |
| N4 | Nithin | A3/A4 dashboard and N3 responses. | PENDING | soc infrastructure/integration/week5_dashboard_integration_test_results.md; soc infrastructure/integration/dashboard_evidence/ |
| N5 | Nithin | Joint authorized scenario with Joy/Siri/Arpith. | PENDING | soc infrastructure/test_data/test_scenarios.md; soc infrastructure/integration/joint_detection_trace.md; sanitized evidence |
| N6 | Nithin | N5 evidence and final release candidate. | PENDING | soc infrastructure/final_infrastructure_validation.md; soc infrastructure/integration/infrastructure_metrics.csv; updated existing setup and evidence docs |
| J1 | Joy | Existing RESP-001 documentation and evidence; no new action authorized. | AWAITING MEMBER UPDATE | infrastructure/response/response_action_spec.md; rollback_procedure.md; response_capability_audit.md; response_test_results.md; response_baseline.md if clarification needed; interface_feasibility.md; existing sanitized evidence |
| J2 | Joy | S2/S3 isolated approval API; A4 for UI checks. | PENDING | infrastructure/response/response_validation_matrix.md; response_test_results.md; evidence/approval/ sanitized responses |
| J3 | Joy | S6 contract; explicit authorization and safety gate for real action. | PENDING | infrastructure/response/integrated_response_test_results.md; response_validation_matrix.md; response_test_results.md; evidence/integrated/; issue_log.md |
| J4 | Joy | S7 joint run and J3 readiness. | PENDING | infrastructure/response/joint_response_trace.md; evidence/joint/; contribution to Siri’s end_to_end_test_results.md |
| J5 | Joy | J3/J4 results. | PENDING | infrastructure/response/final_response_validation.md; response_validation_matrix.md; issue_log.md; existing response docs and sanitized evidence |

## Evidence review and update procedure
1. Each owner sends task ID, branch, remote commit, file links, expected/actual results, evidence mode, blockers and next dependency after each task. Siri checks files at that commit and records review date.
2. Mark READY FOR REVIEW only after files and evidence exist; ACCEPTED only after criteria checked. A reported manual PASS is not integrated execution evidence. A synthetic fixture is not genuine ingestion.
3. At S1/S2 review, resolve benign classification and remaining API tests, then confirm A1 stack, N1/N2 real records and J1 interface feasibility. At S3 verify access individually. At S5/A4/J2 reconcile decisions. Before S6/J3 real mode require explicit safety authorization; otherwise simulation. At S7 reconcile all four traces. At S8 review release and supervisor requirements.
4. For blockers record exact reproduction, impact, owner, dependency, proposed next check and whether simulation/replay is acceptable. Do not mark blocked milestones complete.

## New issue I09 — native benign classification
Synthetic rule-level-zero HTTP check returned Unknown, confidence 0.70, MEDIUM risk 35; expected benign/LOW for this fixture. All safety checks passed; no execution. Siri resumes 65F.5C.3.6A. Do not generalize all unknown events as benign. Genuine alert validation remains separate.

## Shared report template
```text
Date/time and timezone:
Gate / task IDs:
Owner / reviewer:
Branch / verified commit:
Evidence links:
Expected / actual:
Mode and sample size:
Status and unresolved issues:
Next owner / next check:
```

## Plan publication procedure (Siri only)
Replace only the five files in docs/project_plans/ on project/phase2-plans after review. Use a clean separate checkout or worktree; do not switch away from uncommitted backend work. Confirm branch, stage only five named Markdown files, review staged diff, commit, normal push and verify remote. No merge into backend or main merely to publish plans. Existing plan commit 4ad05fad remains in history. Notify all members that the detailed revision supersedes the earlier short plans; task IDs and ownership remain unchanged.
