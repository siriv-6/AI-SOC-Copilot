# Response Validation Matrix

Mode: REAL LAB ACTION
Action ID: RESP-001

Backend and dashboard endpoints, request fields and the approval mechanism are still to be confirmed with Siri and Arpith. Untested cases stay PENDING.

| # | Test case | Expected result | Status | Evidence / notes |
|---|-----------|-----------------|--------|------------------|
| 1 | Valid action and authorized test target | Action is eligible for approval | PENDING | |
| 2 | Required input missing | Request is rejected safely | PENDING | |
| 3 | Target outside permitted scope | Request is rejected | PENDING | |
| 4 | Action not approved | No response is executed | PENDING | Verify with nc that port 22 stays open |
| 5 | Execution fails | Failure is reported and logged | PENDING | |
| 6 | Approved action succeeds | Outcome is independently verified | PENDING | Manual run verified: nc timed out at 09:50:31 UTC (manual_response_test.md); backend-driven run pending |
| 7 | Rollback is performed | Original state is restored | PENDING | Manual rollback verified: nc open at 09:59:09 UTC; backend-driven rollback pending |
| 8 | Duplicate action request | Duplicate handling is controlled and documented | PENDING | |
