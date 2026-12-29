# Risk Register — ExposureChecker

Reviewed fortnightly at supervisor meetings (add "risk review" to every other
meeting agenda). Update Status as risks change: Open / Mitigated / Occurred /
Closed.

| ID | Risk | Likelihood | Impact | Mitigation (prevent) | Response (if it happens) | Status |
|---|---|---|---|---|---|---|
| R-01 | HIBP breach-search API cost exceeds budget | Low | Medium | Free Pwned Passwords range API is the core feature; breach-search spend capped at GBP 10; track spend after first invoice. | Switch to fallback-only mode; note the change in the decision log. | Open |
| R-02 | HIBP API downtime or rate limiting breaks features | Medium | Medium | Cache responses; build the offline fallback dataset during the Week 3–6 spike; design the UI for graceful degradation. | Serve fallback data with a visible notice; both paths covered by tests. | Open |
| R-03 | Too few evaluation participants (need 10–15) | Medium | High | Recruit from Week 18; offer short remote sessions; use coursemate and friend channels; keep sessions under 20 minutes. | Run with minimum 10 and report as a limitation; extend recruitment by 1 week if needed. | Open |
| R-04 | Ethics approval delayed | Low | High | Forms submitted with the contract (15 Dec 2026); chase after two weeks if silent. | No participant contact until written approval; shift study start by a week; Stage 4 has buffer weeks. | Open |
| R-05 | Privacy incident involving participant data | Low | Very high | No plaintext passwords stored or transmitted; emails not retained; anonymised IDs; aggregate results only; consent forms stored separately. | Report to supervisor immediately; document in the decision log; include in critical evaluation. | Open |
| R-06 | Scope creep (extra features squeeze out evaluation) | High | Medium | Non-goals list in the contract; every new feature idea gets a decision-log entry; supervisor sign-off for anything new. | Defer to "future work" section of the report. | Open |
| R-07 | Illness or personal time loss | Medium | Medium | Time log reveals slippage early; Kanban reprioritisation; buffer Weeks 24–26. | Cut optional scope (e.g. export feature) before cutting testing or evaluation. | Open |
| R-08 | Data loss (laptop failure, accidental deletion) | Low | High | Commit and push to GitHub after every work session. | Restore from remote; time lost limited to one session. | Open |
| R-09 | Missing a module deadline | Low | Very high | All milestones in the project checklist; supervisor meetings as checkpoints; reminders set for Deliverable 1 and final report. | Email supervisor immediately with a recovery plan. | Open |

## Review log

| Date | Reviewed by | Changes |
|---|---|---|
| 2026-12-15 | Student | Register created with 9 seeded risks. |
|  |  |  |
