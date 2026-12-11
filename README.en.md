# F5 case-study metrics: measurements and method

[Versão em português](README.md)

This repository documents where the numbers in the F5 case study of my portfolio come from:
<https://jonasaaugusto.github.io/casos/f5/>

The code is private and belongs to F5. There is no code here, only the numbers, the date each was measured, and the method used to get it.

- **Value on site (Nov 26):** snapshot of the numbers published in the portfolio on 2026-11-26.
- **Measured Dec 11:** recount done on 2026-12-11 over the private repositories, using the methods described below.

## Metrics table

| Metric | Method | Value on site (Nov 26) | Measured Dec 11 | Status |
|---|---|---|---|---|
| Sales API routes | HTTP routes documented and numbered in the API docs | 93 | 108 | Checks out; grew |
| Sales API tests | Static count of test functions (`def test_`) in Python test files | 162 files / ~2,239 tests | 195 files / 2,671 tests | Checks out; grew |
| Browser automation tests (Selenium) | Static count of test functions (`def test_`) in Python test files | 136 files / ~1,997 tests | 142 files / 2,040 tests | Checks out |
| Sales chatbot blocks (Blip) | Documented block count, including sub-blocks | 299 blocks in 8 groups | 299 blocks in 8 groups; the flow export has 203 top-level keys | Different methods, both explained below |
| Chatbot validator | Count of distinct rule labels and of individual checks in the validator | "on the order of 100 rules" | 130 distinct labels / 286 checks | Checks out |
| Idempotent chatbot change scripts | Count of change scripts present in the repository | 162 | 87 | 162 does not reproduce; site corrected to 87 |
| Operations dashboard: size | Python + JavaScript lines of code, excluding tests and third-party libraries | ~18k lines | ~29,600 (13,349 Python + 16,230 JS) | Grew |
| Operations dashboard: tests | Back-end test functions (pytest) and front-end `it()`/`test()` calls | ~318 back (22 files) + 33 front | 487 back / 29 front | Grew |
| After-sales agent: tests | Static count of `it()`/`test()` calls (Jest/Vitest) | "6,000+ tests" | 4,732 calls in 337 files (1,793 in the agent module alone) | 6,000+ does not reproduce and was removed from the site |
| After-sales agent evaluation battery | Recorded rounds of the adversarial battery (100 conversations, 10 LLM judges per round) | Score from 44 to 99 | 83 rounds; latest: r49 99 (2 critical), r50 97 (2), r51 99 (3), r52 99 (1), r53 99 (2) | Production gate (0 critical) not met yet; pilot with real customers since 2026-12-02 |
| Cataloged agent fixes | Count of entries in the fix catalog, by state | 221 | 264 (215 approved on retest; 49 in another state) | Grew |
| Electricity-bill discount bot | Static count of test functions (`def test_`) in a separate codebase | - | 478 test functions in 36 files | Measured Dec 11 |
| Phone-number server (Redroid on Hetzner) | Manual measurements recorded on 2026-11-25/26 | Boot ~20 s and ~1.1 GB per phone; 2 phones in 8 GB; 3rd refused; 2 SMS per 24 h lock | Not re-measurable by script | Documented in the Nov 25–26 measurements |

## How the counts were made

- **Sales API HTTP routes (FastAPI):** count of the routes listed and numbered in the API's own documentation. Each route is a method + path pair.
- **Python tests (pytest):** static count, without running the suite. Every function whose definition starts with `def test_` inside test files (files whose name starts with `test_`) is counted. Parametrized tests count once, because the count is done on the source text, not at run time.
- **JavaScript/TypeScript tests (Jest/Vitest):** static count of `it(` and `test(` calls in test files. Cases generated at run time (for example `it.each` over a table of inputs) count once.
- **Chatbot blocks (Blip):** two numbers with different methods. 299 comes from the documented count of the flow, which includes sub-blocks and groups them into 8 groups. 203 is the number of top-level keys in the exported flow file, which does not break out sub-blocks. Both are correct for what they measure.
- **Chatbot validator:** each rule has a label. Distinct labels (130) are counted, plus the total number of places in the code where a check is made (286), since one rule can be checked in more than one place.
- **Idempotent change scripts:** count of the chatbot flow change scripts present in the repository on the measurement date.
- **Dashboard lines:** Python and JavaScript lines of code, excluding test files and third-party libraries copied into the project.
- **Agent evaluation battery:** each round runs 100 adversarial conversations against the agent, and each conversation is judged by 10 LLM judges. The round gets a 0–100 score and a count of critical failures. The production gate requires 0 critical failures.
- **Cataloged fixes:** count of entries in the agent's fix catalog, split by recorded state (approved on retest or another state).
- **Phone-number server:** boot time, memory per emulated phone (Redroid) and phone limit were measured by hand on the server on 2026-11-25/26 and recorded at the time. No script redoes this measurement.

## Limitations

- The code is private and belongs to F5. The numbers therefore come from static counts I ran myself over the repositories; they cannot be reproduced without access to the code.
- Every number is dated. The site figures are a snapshot of 2026-11-26; the recount is from 2026-12-11. The projects are still active, so the numbers change.
- Numbers that did not reproduce in the recount (the after-sales agent's "6,000+ tests" and the 162 chatbot change scripts) were removed or corrected in the portfolio.
- Static counts do not say whether tests pass; they say how many tests exist in the code.
