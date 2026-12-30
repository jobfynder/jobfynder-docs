# Authenticated support UAT • December 29, 2026

> [Current private intake release review](RELEASE.md) supersedes prior pending checks. Both manual transfers passed. Authenticated ClickConnector identity stays disabled.

**Local functional UAT passed for all five roles. [Hosted private intake passed for all five roles](hosted/README.md). Manual transfers passed in the later fallback run. Operational signoff remains open.**

The test used the running React Router app and NestJS AppModule with PostgreSQL 17 on loopback. Synthetic users signed in through the actual login screen. The browser verified the returned user ID against the fixture. Login, JWT guard, API response wrapper, support service and database were real. The local bootstrap disabled the unrelated AI provider. No third-party traffic was allowed from the automated test browser. Provider checks were performed separately in signed-in Chrome and with public HTTPS GET requests.

Backend [8c01126](https://github.com/jobfynder-admin/jobFynder-BE-nestJS/commit/8c01126) and frontend [9bd0154](https://github.com/jobfynder-admin/jobFynder-FE-vite/commit/9bd0154). The no-plan run used the API prefix fix before final copy and throttle messaging changes. The active-plan run used the final frontend commit. A disposable database was initialized from the Prisma schema. The standalone additive migration was separately exercised against PostgreSQL.

## Role matrix

Each row passed desktop sign-in, account menu, private text submission (HTTP 201), saved receipt, close, mobile navigation, reopen, same receipt from a new GET (HTTP 200), empty draft and logout. Dialog scroll width stayed within client width. Screens were 1366 × 900 and 390 × 900 in Chrome, not hardware devices. The mobile check reopened the desktop receipt. It did not submit a second case. The active-plan pass additionally checked the Wish list and Updates links.

| Role and category | No subscription | Local active-plan fixture |
|---|---|---|
| Consultant • bug | [Desktop](uat-CONSULTANT-1366.png) / [Mobile](uat-CONSULTANT-390.png) | [Desktop](plan-CONSULTANT-1366.png) / [Mobile](plan-CONSULTANT-390.png) |
| IT Recruiter • billing | [Desktop](uat-RECRUITER-1366.png) / [Mobile](uat-RECRUITER-390.png) | [Desktop](plan-RECRUITER-1366.png) / [Mobile](plan-RECRUITER-390.png) |
| Bench Sales Recruiter • private idea | [Desktop](uat-BENCH_SALES-1366.png) / [Mobile](uat-BENCH_SALES-390.png) | [Desktop](plan-BENCH_SALES-1366.png) / [Mobile](plan-BENCH_SALES-390.png) |
| Employer • restricted trust | [Desktop](uat-EMPLOYER-1366.png) / [Mobile](uat-EMPLOYER-390.png) | [Desktop](plan-EMPLOYER-1366.png) / [Mobile](plan-EMPLOYER-390.png) |
| Service Provider • marketplace | [Desktop](uat-SERVICE_PROVIDER-1366.png) / [Mobile](uat-SERVICE_PROVIDER-390.png) | [Desktop](plan-SERVICE_PROVIDER-1366.png) / [Mobile](plan-SERVICE_PROVIDER-390.png) |

The first sequential no-plan run hit HTTP 429 on role four after repeated dashboard loads. The UI showed retry. The last two roles passed in a fresh test server run at default limits. The five-role active-plan sequence used local development mode with no global IP throttle. The ten-report limit remains in the support service. This is not a production load test. Active-plan fixtures used local billing records only, without external IDs, payment or gateway calls. They do not test organization billing or addons.

## Negative and operational checks

* [Public recovery](uat-public.png) passed in a fresh browser. From login, open Need help signing in, search Consultant, then reach the contact page and inspect the email link. No receipt history or outgoing message.
* Five authenticated API histories were disjoint. Each omitted text, each ordinary user lacked operator permissions, and the same-browser active-plan sequence exposed no previous receipt. Concurrent requests sharing one key returned one ID. Forged sender and organization fields did not change ownership. A bad category returned 400. Anonymous and revoked access returned 401.
* [Ordinary operator](operator-5.png) and [restricted reviewer](operator-6.png) signed in separately and saw only their own queue type. Each claimed a report, confirmed a synthetic LOCAL reference and located it in transfer history. API checks confirmed 404 for unauthorized queue and claim attempts, no details before claim, secret redaction, audited transitions, 409 on release after confirmation and delivery visible to the sender. All displayed transfers are local simulations.
* The UI originally omitted the /api prefix. Reproduced the contract discrepancy and added explicit path assertions. The final test suite also checks 429 handling and the opt-in KB URL. Fourteen frontend tests passed. TypeScript passed. Targeted ESLint reported zero errors and five React refresh warnings. [API CI](https://github.com/jobfynder-admin/jobFynder-BE-nestJS/actions/runs/52465442647) and [monitor CI](https://github.com/jobfynder-admin/jobFynder-BE-nestJS/actions/runs/52467009836) passed. The five backend tests included the isolated DB suite locally. Frontend Workers build passed.
* Signed-in ProductLift showed public Roadmap, Wish list and Updates. Guest submission is allowed with manual approval. Voting requires sign-in. GET /, /t/wish-list and /t/updates on feedback.jobfynder.com each returned 200. No real posts or votes.
* ClickConnector’s Visit Knowledge Base opened https://jobfynder.helpcenter.guide/ (200). Consultant and bench sales articles contained placeholder editor instructions. No selected online timezone was shown. Do not enable the KB flag, advertise availability or treat widget installation as verified user isolation.

[Configuration](../CUSTOMER-EXPERIENCE-INTEGRATIONS.md) · [Remaining gates](../CUSTOMER-SUPPORT-OPERATIONS.md) · [Article drafts](HELP-ARTICLES.md)
