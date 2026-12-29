# Customer support operations

> [Latest staging and provider results](support-uat/hosted/PROVIDERS.md) supersede the earlier pending checks below. Both synthetic deliveries confirmed. Keep authenticated widget identity disabled.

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

## Acceptance evidence · December 29

[Authenticated role matrix, operator tests and release gaps](support-uat/README.md) supersede the earlier component-only screenshots. [Draft support articles](support-uat/HELP-ARTICLES.md) are for GTM review, not public release. Keep VITE_CLICKCONNECTOR_KB off until replacing the sample articles and verifying the public search results.

### Open gates

1. Repeat on approved staging with production-equivalent rate limits, real mobile browsers, tenant membership, employer addons, concurrent tabs and the intended CSP and CSRF configuration. Confirm mailbox receipt with an authorized recipient.
2. Confirm staffed hours and privacy policy. Review protected-queue procedures, transfer recovery and alert routing. Rehearse with the named primary and backup.
3. Validate the ClickConnector widget only after verifying identity and session reset. Use an isolated provider destination to check transfer, signing, retry, timeouts and notifications. Verify ProductLift moderation and voting without publishing test content to the live portal.
4. Keep P1 surveys, Dittofeed and Hermes disabled until approval. No signoff is implied by local results.


## Remaining work estimates

Planning ranges in engineering days, excluding vendor responses, approvals and editorial coverage. Re-estimate after UAT.

* P0 first, 4–8 days plus external review. Validate contact and restricted reply paths, train staff, agree retention and deletion, test safe identity/reset and KB availability, verify alert routing and complete authenticated UAT. Keep manual delivery if contracts cannot be proven. Add 3–6 days for verified adapters if supported.
* P1 after P0 validation, 5–8 days for invitation ledger, scale validation, sampling, expiration, skip, cooldown and one pilot event. Then 3–5 days for Dittofeed event minimization, preference checks, suppression and replay protection. Then 4–7 days for asynchronous Hermes duplicate suggestions and human-approved escalation.
* P2, 2–4 days only if native reporting leaves gaps. Establish denominators and minimum segment sizes, then address missing views.
