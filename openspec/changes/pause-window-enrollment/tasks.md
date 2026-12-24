## 0. Owner decision — blocking
- [ ] 0.1 Answer Q1–Q6 in `proposal.md`; record the answers as owner decision(s) D-NN and/or an owner-approved reglament amendment
- [ ] 0.2 Update the PRD scope and the reglament basis; do not mark an unanswered option as decided

## 1. Specification and design (only after task 0.1)
- [ ] 1.1 Add the `windows` and `booking` delta specs with Given/When/Then scenarios for closure, visibility of the reason, reopen, every permission and precedence boundary
- [ ] 1.2 Update `design/DESIGN.md` and `design/state-map.md` with an explicit row and distinct accessible variant for enrollment closed and reopened; do not reuse `closed` (< 2 h) or `cancelled`
- [ ] 1.3 Update the API contract, its version, generated models and generated client from the decided observable state and reason

## 2. Implementation and proof (only after task 0.1)
- [ ] 2.1 Write the failing backend and frontend tests first for every delta scenario, including closure, reason validation, permissions, persistence, existing bookings and reopening; show the red run
- [ ] 2.2 Implement the single shared availability decision, persistence/migration, teacher operation(s), UI state/reason and error mapping without changing the ordinary rules
- [ ] 2.3 Cover races with create/cancel-window/close/reopen and verify that reopen restores only the ordinary rules for available slots
- [ ] 2.4 Run every check in `AGENTS.md`, inspect the manual design audit, and confirm no out-of-scope notification/approval/reschedule path exists
