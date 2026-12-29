# Decision Log — ExposureChecker

One entry per significant decision. Rule of thumb: if you would mention it in
the report's design or critical evaluation chapter, it goes here. Minimum one
entry per week, even if the entry is "no significant decisions".

Format: ID, date, decision, options considered, rationale, consequence.

> Note: D-001 to D-008 were made during the planning phase (Nov–Dec 2026) and
> back-filled into this log on 15 December 2026, when the project contract and
> ethics forms were submitted.

| ID | Date | Decision | Options considered | Rationale | Consequence |
|---|---|---|---|---|---|
| D-001 | 2026-12-15 (planning phase) | Project choice: ExposureCheck — a personal digital security exposure assessment web app (HIBP breach check + k-anonymity password check + weighted score + prioritised plan). | Password manager; phishing training tool; breach checker without scoring. | Combines a real external API, a privacy-preserving technique and a measurable human evaluation — strong fit for the aims and good distinction potential. | Scope fixed in the project contract; changes require a new log entry. |
| D-002 | 2026-12-15 (planning phase) | Tech stack: Python 3, Flask, SQLite, server-rendered templates, Chart.js, pytest. | Django; Node/Express; React SPA front end. | Lightweight, no build pipeline, free, familiar, and sufficient for a server-rendered app with charts. JavaScript kept minimal (Web Crypto only). | Simple architecture; k-anonymity hashing must run in the browser, so one JS module is required. |
| D-003 | 2026-12-15 (planning phase) | Password check uses k-anonymity: SHA-1 computed client-side with Web Crypto; only the 5-hex-character prefix is sent to the Pwned Passwords range API. | Server-side hashing (full password sent over HTTPS); sending the raw password to an API. | Strictest interpretation of "the full password never leaves the user's session"; supported by the literature (Sweeney 2002; HIBP range API design). | Requires a browser JS module and an automated test asserting only the prefix ever leaves the client. |
| D-004 | 2026-12-15 | Breach data source: HIBP breach-search API with a paid key (approx. US$3.50/month), total spend capped at GBP 10, plus an offline fallback dataset. | Free tier only; no fallback; build a scraper. | The email search endpoint requires a paid subscription; the fallback removes both the cost risk and the downtime risk. | The app must degrade gracefully — both online and fallback paths need tests. |
| D-005 | 2026-12-15 (planning phase) | Scoring model: transparent weighted criteria on a 0–100 scale with grade bands, mapped to NIST CSF 2.0 and CIS Controls v8 IG1. | Opaque computed score; simple pass/fail checklist. | Transparency supports behaviour change (protection motivation theory) and makes the pre/post evaluation measurable. | Every weight needs a documented rationale; a sensitivity check on weights is planned. |
| D-006 | 2026-12-15 (planning phase) | Methodology: Kanban board with TDD for pure functions (scoring, hashing); weekly decision log; time log. | Scrum sprints; waterfall. | Solo developer with fluid scope suits Kanban; TDD gives the highest-risk logic (scoring, k-anonymity) verified coverage. | Board, log and commit history are assessed evidence — must be maintained weekly. |
| D-007 | 2026-12-15 (planning phase) | Evaluation: pre/post-test study with 10–15 participants, SUS questionnaire, Wilcoxon signed-rank test on score changes. | Usability testing only; no user study; larger survey. | The aim is to demonstrate measurable improvement in exposure scores, which requires a before/after design. | Ethics approval required before recruitment; recruitment starts Week 18; minimum n = 10. |
| D-008 | 2026-12-15 | Data and ethics stance: no plaintext passwords stored or transmitted; emails not retained beyond the session; anonymised participant IDs; aggregate results only (UK GDPR data minimisation). | Storing emails for repeat checks; local plaintext cache. | Minimises privacy risk and matches the ethics forms submitted with the contract. | Shapes the database design (caches only) and the consent form wording. |

## Template for new entries

| ID | Date | Decision | Options considered | Rationale | Consequence |
|---|---|---|---|---|---|
| D-009 | YYYY-MM-DD |  |  |  |  |
