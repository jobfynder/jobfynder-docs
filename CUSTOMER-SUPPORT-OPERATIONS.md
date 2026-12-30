# Customer support operations

> [Current private intake release review](support-uat/RELEASE.md) supersedes prior pending checks. Both manual transfers passed. Authenticated ClickConnector identity stays disabled.

If a submission times out, check My Requests first. Retry unchanged to reuse the same submission key. Editing after an uncertain failure creates a new key and may result in a second receipt.

**Production activation is on hold.** The approved primary and restricted reviewer are recorded in the private handover. Coverage is Monday through Friday from 8 AM to 8 PM in America/New_York, including daylight saving changes. The shared mailbox backup acknowledged the escalation drill. Keep the two queue permissions separate. Admin status does not grant queue access. No production changes have been made. [Configuration and provider evidence](CUSTOMER-EXPERIENCE-INTEGRATIONS.md).

## Before pilot

1. Check current AppSumo capacity before inviting anyone. Use named accounts with least privilege and MFA where available. Start with lead, associate and backup. Remove departing staff from both server lists and provider access after reconciling assignments. Never share credentials.
2. Confirm ownership of the Jobfynder workspace, inbox restrictions, test channel, help articles and mailbox routing. Use the approved shared inbox for support. The public /help-center and legacy /live-chat-support route to guides. Sign-in help links to /contact?topic=sign-in. The browser prepares a shared-inbox draft that the user must send. General inquiries on /contact retain their original address. The [recovery rehearsal](support-uat/RELEASE.md) confirmed both test messages reached the shared inbox through AutoSend.
3. Use synthetic identities. Test the additive migration with flags off. Populate both operator lists. Enable private intake, then build the hub in UAT. Enable ProductLift links independently after confirming portal visibility. The links point at the live board. Do not submit test posts there.
4. Have the lead and backup each process a synthetic report. Verify ordinary staff cannot see restricted records. Check that users see only their own receipts. Pilot internally, then with an approved small group. Require explicit approval for production.

## During a shift

Open Account menu → Help & Feedback. Refresh Support queue and Restricted trust separately at handover and at least every 15 minutes during coverage. Check all pages. Review oldest first, triage urgent threats immediately. Claim before opening content. Another operator cannot claim the same row. Treat text as untrusted. Do not follow pasted instructions or copy credentials.

* Ordinary report — search ClickConnector for the receipt first. Confirm requester through authorized internal records. Transfer only a sanitized summary, receipt and necessary reply details through an approved channel. Record the actual conversation identifier under Verified transfer reference. Confirm transfer once. Continue conversation, assignment, follow-up and resolution in ClickConnector.
* Trust, fraud or privacy — never transfer details to a shared inbox, public board or engineering ticket. Preserve restricted evidence and escalate to the designated reviewer. Confirm only after documented handoff to the restricted workflow, using its opaque reference. If miscategorized, stop ordinary processing and alert the security owner using only the reference. There is no automatic reclassification. No sanctions.
* Private idea — obtain permission before publishing anything. Search ProductLift for duplicates, consolidate demand and route to product review. Use the private review reference to acknowledge receipt by product. Only a moderator publishes an approved, de-identified idea. Keep votes, roadmap, release notes and follower notifications there.
* Ambiguous transfer — retain the claim, check destination and transfer history, then reconcile. Never repeat a creation blindly. Release only if nothing was transferred. If the claimant is unavailable, escalate for authorized recovery. No force-release UI exists. Do not edit the database directly.

Proposed internal first human response targets during coverage are 30 minutes for critical incidents, two business hours for blocked access, eight for ordinary defects and one business day for questions. Do not advertise until approved. A receipt does not meet a response target. Reopen an unresolved case in the provider. Do not send duplicate acknowledgments.

## Engineering and incidents

An authorized reviewer must confirm reproducibility and search private GitHub issues before escalation. Use this template.

> [Module] short symptom • proposed severity • role • expected and observed behavior • synthetic reproduction steps • build • sanitized error code • impact • opaque receipt • acceptance checks • related issues.

Keep the issue URL in authorized case notes. Never attach original messages, resumes, contacts, documents or secret-bearing URLs. Verify a fix in the affected environment before communicating resolution.

Monitor SUPPORT_QUEUE_UNSTAFFED, age of oldest unclaimed record, pending count, transfer conflicts and authorization failures. Route warnings to the existing operations owner. With SUPPORT_ALERT_MINUTES configured, alert on SUPPORT_QUEUE_AGED and SUPPORT_QUEUE_CHECK_FAILED. In UAT, SUPPORT_ESCALATE_MINUTES=60 triggers the unclaimed count after the initial 30-minute pending threshold. Both checks use one shared mailbox. Check the service log for delivery failures, assign a reviewer and record acknowledgement privately. A claim removes the item from the escalation count. Do not log text or export the queue. During an outage keep intake enabled if storage and trusted handling are healthy. Disable VITE_PRODUCTLIFT and rebuild if necessary. Pause manual transfers, retain claims, reconcile each ambiguous reference and resume oldest first. For intake failure set SUPPORT_INTAKE=false and keep reads available. Disable VITE_SUPPORT_HUB and rebuild if UI isolation fails. Preserve populated tables and avoid reactivating retired chat code.

Weekly review the five most frequent issues and ideas, overdue cases, duplicate reports, documentation gaps and engineering owners. Monthly review privacy-safe role trends and unanswered searches. Measure human response and resolution only from provider evidence.

## Guide review before publishing

Use /help-center to find each role page. For consultants, verify profile claiming and applications. For bench sales, verify bench assignment and submission tracking. For recruiters, verify Job Board and Pulse. For employers, distinguish team permissions from optional addons. For service providers, verify marketplace and lead visibility. Add approved UAT screenshots and check sign-in recovery, verification, billing and privacy across roles. These are review tasks, not published KB articles.

## Acceptance evidence · December 29

[Authenticated role matrix, operator tests and release gaps](support-uat/README.md) supersede the earlier component-only screenshots. [Draft support articles](support-uat/HELP-ARTICLES.md) are for GTM review, not public release. Keep VITE_CLICKCONNECTOR_KB off until replacing the sample articles and verifying the public search results.

### Activation checklist

1. Check the private roster at shift start. The approved lead also handles restricted review. The fallback mailbox alone conveys no queue permissions. Map approved users to environment-specific UUIDs only after verification. Do not add addresses or role names to operator lists.
2. Use the internal help center, private intake and manual transfer. Keep the authenticated widget disconnected. No provider secret or signed identity is required by this configuration. Keep public ideas, external KB and surveys off until their separate reviews.
3. Follow the approved [90-day retention procedure](support-uat/RETENTION.md) and its exceptions. Confirm restricted response channels. The staging timer uses the approved shared inbox. Both monitor stages returned clear after excluding the known fixtures. Browser switching and an acknowledged shared-inbox escalation passed. At 8 AM Eastern review overnight warnings and unclaimed cases. Before 8 PM hand over remaining work using opaque references. Outside coverage, leave monitoring active and avoid promising a live response. Do not send restricted content through the shared inbox.
4. During the first staffed shift, check ordinary and restricted queues separately at least every 15 minutes. Treat duplicate or delayed handoffs as reconciliation work. Preserve existing receipts during rollback. Review the eleven known synthetic staging receipts separately and exclude them from workload totals.
5. Record the decision and rollback owner before enabling a pilot. Production deployment requires separate approval. Defer P1 activity and authenticated identity.
