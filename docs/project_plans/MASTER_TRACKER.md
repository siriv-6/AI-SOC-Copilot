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

Old local backend must not be merged because of oversized history. Review PRs; no force push. Confirm latest branch state before integration. Proposed repository home for these five documents: `docs/project_plans/` on the shared backend branch after review.

## Milestone gates (all open until evidence accepted)
| Gate | Owner / tasks | Current evidence | Acceptance |
|---|---|---|---|
| G1 Backend and agent audit | S1–S2, A1 | 201 tests; corrections local | Verified API, contract, agent map, published commit |
| G2 Genuine alert and dashboard | N1–N4, S3–S4, A2–A3 | Synthetic fixtures only; UI pending | Genuine trace or reproducible blocker |
| G3 Contextual recommendations | S5, A4 | Backend implemented; contract review pending | Evidence, effects, cautions, UI mapping |
| G4 Analyst decisions | S5, A4, J2 | Approval/audit implemented | UI and API decisions match, no execution |
| G5 Controlled execution | S6, J1/J3, A5 | Manual PASS reported | Safe real action or labelled simulation |
| G6 Audit and rollback | S6, J3, A5 | Approval audit only; manual rollback reported | Execution/verification/recovery records |
| G7 Joint end-to-end | S7, A6, N5, J4 | Pending | Trace and evidence for rejected and approved paths |
| G8 Objective 1 regression | S8 | 201 curated tests; full regression pending | Model/API/legacy tests or documented failures |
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
| Plans and tracker | Siri | All | docs/project_plans/ — generated locally, not pushed |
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
| I01 | P0 | Siri | Corrected API retest and publish S1/S2 |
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
