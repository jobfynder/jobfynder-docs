# Customer support operations

**Release status — hold.** Require a named GTM lead, backup and restricted trust reviewer. Obtain staffed hours, retention approval, test identities and approval for any external transfer. No production changes have been made. [Configuration and provider evidence](CUSTOMER-EXPERIENCE-INTEGRATIONS.md).

## Before pilot

1. Check current AppSumo capacity before inviting anyone. Use named accounts with least privilege and MFA where available. Start with lead, associate and backup. Remove departing staff from both server lists and provider access after reconciling assignments. Never share credentials.
2. Confirm ownership of the Jobfynder workspace, inbox restrictions, test channel, help articles and mailbox routing. No provisioned support mailbox is assumed. The public /help-center and legacy /live-chat-support route to guides. /contact opens a leadership email draft. Test with an approved recipient before promising assistance. No staffed hours are approved.
3. Use synthetic identities. Test the additive migration with flags off. Populate both operator lists. Enable private intake, then build the hub in UAT. Enable ProductLift links independently after confirming portal visibility. The links point at the live board. Do not submit test posts there.
4. Have the lead and backup each process a synthetic report. Verify ordinary staff cannot see restricted records. Check that users see only their own receipts. Pilot internally, then with an approved small group. Require explicit approval for production.

## During a shift

Open Account menu → Help & Feedback. Refresh Support queue and Restricted trust separately at handover and at least every 15 minutes during proposed coverage. Check all pages. Review oldest first, triage urgent threats immediately. Claim before opening content. Another operator cannot claim the same row. Treat text as untrusted. Do not follow pasted instructions or copy credentials.

* Ordinary report — search ClickConnector for the receipt first. Confirm requester through authorized internal records. Transfer only a sanitized summary, receipt and necessary reply details through an approved channel. Record the actual conversation identifier under Verified transfer reference. Confirm transfer once. Continue conversation, assignment, follow-up and resolution in ClickConnector.
* Trust, fraud or privacy — never transfer details to a shared inbox, public board or engineering ticket. Preserve restricted evidence and escalate to the designated reviewer. Confirm only after documented handoff to the restricted workflow, using its opaque reference. If miscategorized, stop ordinary processing and alert the security owner using only the reference. There is no automatic reclassification. No sanctions.
* Private idea — obtain permission before publishing anything. Search ProductLift for duplicates, consolidate demand and route to product review. Use the private review reference to acknowledge receipt by product. Only a moderator publishes an approved, de-identified idea. Keep votes, roadmap, release notes and follower notifications there.
* Ambiguous transfer — retain the claim, check destination and transfer history, then reconcile. Never repeat a creation blindly. Release only if nothing was transferred. If the claimant is unavailable, escalate for authorized recovery. No force-release UI exists. Do not edit the database directly.

Proposed internal first human response targets during coverage are 30 minutes for critical incidents, two business hours for blocked access, eight for ordinary defects and one business day for questions. Do not advertise until approved. A receipt does not meet a response target. Reopen an unresolved case in the provider. Do not send duplicate acknowledgments.

## Engineering and incidents

An authorized reviewer must confirm reproducibility and search private GitHub issues before escalation. Use this template.

> [Module] short symptom • proposed severity • role • expected and observed behavior • synthetic reproduction steps • build • sanitized error code • impact • opaque receipt • acceptance checks • related issues.

Keep the issue URL in authorized case notes. Never attach original messages, resumes, contacts, documents or secret-bearing URLs. Verify a fix in the affected environment before communicating resolution.

Monitor SUPPORT_QUEUE_UNSTAFFED, age of oldest unclaimed record, pending count, transfer conflicts and authorization failures. Route warnings to the existing operations owner. With SUPPORT_ALERT_MINUTES configured, alert on SUPPORT_QUEUE_AGED and SUPPORT_QUEUE_CHECK_FAILED. Verify escalation delivery to the duty lead in UAT. Do not log text or export the queue. During an outage keep intake enabled if storage and trusted handling are healthy. Disable VITE_PRODUCTLIFT and rebuild if necessary. Pause manual transfers, retain claims, reconcile each ambiguous reference and resume oldest first. For intake failure set SUPPORT_INTAKE=false and keep reads available. Disable VITE_SUPPORT_HUB and rebuild if UI isolation fails. Preserve populated tables and avoid reactivating retired chat code.

Weekly review the five most frequent issues and ideas, overdue cases, duplicate reports, documentation gaps and engineering owners. Monthly review privacy-safe role trends and unanswered searches. Measure human response and resolution only from provider evidence.

## Guide review before publishing

Use /help-center to find each role page. For consultants, verify profile claiming and applications. For bench sales, verify bench assignment and submission tracking. For recruiters, verify Job Board and Pulse. For employers, distinguish team permissions from optional addons. For service providers, verify marketplace and lead visibility. Add approved UAT screenshots and check sign-in recovery, verification, billing and privacy across roles. These are review tasks, not published KB articles.

## Acceptance evidence · 29 December 2026

Isolated local runs with synthetic data. These are component screenshots with mocked API responses, not signed-in UAT or proof of provider delivery. Browser requests outside localhost were blocked.

| Check | Result and scope |
|---|---|
| A01, A08, A18 | 12 Vitest tests across HelpHub, HelpHubMenu and privateHeader passed. The jsdom role tests stub menu layout. A separate Chrome harness opened the actual account menu and dialog with synthetic consultant, bench_sales, recruiter, employer and service_provider users. A demo submission displayed a receipt. At 390 and 1366 pixels the dialog client and scroll widths matched at 390 and 510 respectively. No full app, plan, real device or Messenger signoff. |
| A03–A07, A12–A13, A20 | Five Jest tests passed with PostgreSQL 17 and the additive migration, including parallel replay, exclusive claims, user filtering, restricted access, redaction, quota, count-only scheduled warnings and read preservation after disabling writes. Component tests cover key reuse after network failure, draft remount, Escape and operator confirmation. No full session, CSRF or live provider tests. |
| A09–A11, A16, A19, A21 | Native ProductLift link tested without identity. No SSO, webhook, attachment, AI or notification sender enabled. No claim of verified external delivery, provider outage recovery, provider logout or security signoff. |
| Tooling | Backend build typecheck and changed-file lint passed. [Backend CI](https://github.com/jobfynder-admin/jobFynder-BE-nestJS/actions/runs/52465442647) passed. FE application typecheck passed. Targeted lint returned zero errors and four route export warnings. Local FE used existing workspace dependencies. Frontend Workers check passed for PR 101. |

[Mobile screenshot](support-390.png) · [Desktop screenshot](support-1366.png)

### Outstanding UAT protocol

Record environment, build SHA, tester, synthetic role, expected and actual outcome, timestamp and redacted evidence for each run. Stop on any privacy failure.

1. A01–A04, A08 and A18–A20. Check free and paid users on real mobile and desktop. Sign out A with a draft and a receipt, sign in B, test Back, refresh, another tab and tampered identifiers. Verify focus return, empty states, pagination, CSRF, CSP, safe logs and secret-free frontend. Verify no private data on public pages. Test public recovery through an approved mailbox.
2. A05–A13 and A21. Disable provider access and submit twice concurrently. Expect one receipt and no automatic outbound action. Claim with two operators, reconcile an interrupted handoff, confirm only once, check provider isolation, and verify no duplicate messages. Test trust escalation and private suggestion moderation without publishing.
3. A16–A17 and A22. Keep Hermes off. Rehearse sanitized issue approval and train primary and backup with approved KB content. Require GTM acceptance before release.
4. A14–A15 and A23 remain deferred. Retest any enabled webhook with invalid, duplicate and reordered deliveries before activation.

## Remaining work estimates

Planning ranges in engineering days, excluding vendor responses, approvals and editorial coverage. Re-estimate after UAT.

* P0 first, 4–8 days plus external review. Validate contact and restricted reply paths, train staff, agree retention and deletion, test safe identity/reset and KB availability, verify alert routing and complete authenticated UAT. Keep manual delivery if contracts cannot be proven. Add 3–6 days for verified adapters if supported.
* P1 after P0 validation, 5–8 days for invitation ledger, scale validation, sampling, expiration, skip, cooldown and one pilot event. Then 3–5 days for Dittofeed event minimization, preference checks, suppression and replay protection. Then 4–7 days for asynchronous Hermes duplicate suggestions and human-approved escalation.
* P2, 2–4 days only if native reporting leaves gaps. Establish denominators and minimum segment sizes, then address missing views.
