# Private support intake release review

30 December 2026 UTC · Decision for reviewers

**Ready for engineering review. Hold production activation.** Use private, text-only intake and named operators for manual transfers. Authenticated ClickConnector identity is excluded. The portal, external knowledge base, and intake have independent switches. Keep all disabled by default. No paid upgrade, new provider key, webhook or automated forwarding is needed.

## Engineering review on 30 December 2026 UTC

Review docs #71, backend #145 → #146 → #147 → #148, frontend #101, then docs #72. This evidence supersedes the earlier snapshots below.

- Frontend c19b0b71 passed 49 targeted tests and type checking. Support and feedback drafts use the approved shared mailbox. General contact keeps its existing destination. An unchanged retry reuses its submission key. Editing after an uncertain failure starts a separate submission.
- Cloudflare preview 4bb568e6 passed nine Chromium visits including /live-chat-support and /submit-feedback. Each document loaded with a distinct nonce and blocked an unauthorized inline script. Third-party traffic was isolated. The earlier five-role hosted runs predate these frontend changes.
- Backend service and script checks passed (23 Jest and five Node tests). The final backend update 2fb4ea06 changes the baseline scripts and instructions only. The read-only UAT check matched 148 rows and 54 schema entries. Five rows were rolled back. Of 143 completed entries, 130 matched the combined Git tree and 12 matched historical files byte for byte. The original company migration remains unavailable.
- A disposable PostgreSQL 17 replay applied all 131 migrations from the combined tree including seven additions from 76c619f8. The reconstructed schema matched inside a transaction. After rollback the verifier rejected the incomplete schema. No shared history was rewritten. Require separate production baseline approval or the verified original before activation. Keep AutoSend active while primary SMTP is blocked.

## 29 December snapshot of recovery, staffing and policy sign-off

The owner approved the lead and restricted reviewer in the private handover. Coverage runs Monday through Friday, 8 AM to 8 PM Eastern local time (America/New_York). The shared inbox escalation was acknowledged. The backup remains unnamed and has no implied access. Keep ordinary and restricted access lists separate. No permissions changed.

**Retention approved.** Ordinary intake text is eligible for manual review 90 days after independent closure. Exclude restricted reports, holds, active cases and reopened reports. Use [the runbook](RETENTION.md). The completed backend stack rejects other intervals. The approval flag remains off. Disposable tests exercised preview, exclusions, repeatability and rollback. There is no automated deletion.

**Recovery delivered.** Backend 6a039c6 routes password reset mail through the existing delivery service. SMTP failed previously. Keep AutoSend enabled. The staging harness sent the sign-in draft and a test-labelled reset template with an unusable placeholder to the single approved mailbox. The owner confirmed both in the inbox. No user reset occurred. Real codes remain addressed to the registered account owner. Provider response text is omitted from failure logs.

**Frontend policy.** Frontend 04a4f9b protects server-rendered /login, /sign-in, /forgot-password, /help-center and /contact documents with per-response script nonces, private no-store caching and restrictions on framing, forms, objects and base URLs. Sign-in help links to /contact?topic=sign-in. The general contact route keeps its previous address. The policy applies on full document loads. SPA navigation inherits the initial document policy.

**Browser checks.** The local release build and the Cloudflare PR preview (version 6397674c) each passed seven Chromium visits including a repeat login. Each response returned 200, a distinct nonce and private no-store. The intended forms loaded, the help link selected the recovery draft, and the browser blocked a deliberately unapproved inline script on every visit. Third-party traffic was blocked in the harness. No external analytics functionality was tested. Do not enable external chat identity or assume the policy covers unrelated application entry points.

**Release tests.** 45 frontend tests, 23 backend service and guard tests and five operator script tests passed. Type checking and the release frontend build passed. Repeat the earlier commands with supportCsp added to the Vitest selection and src/mail/mail.service.spec.ts added to the Jest selection.

## 29 December UAT baseline and release checks

**Engineering checks passed for private intake. Keep production disabled.** These results supersede earlier rehearsal notes. The scope is the existing staging database and the fallback without authenticated third-party chat.

| Check | Result and scope |
|---|---|
| Migration history | Backend aec2471 pins the reviewed history and schema fingerprints. The read-only check matched the complete UAT ledger and 54 company schema entries. The local 124-migration replay matched after applying the reconstructed changes in a transaction. It rolled back. The checker correctly rejected the unmodified replay without the company change. No shared schema or ledger writes. |
| Historical exception | One original SQL file remains unavailable. Its checksum stays intact. The accepted UAT snapshot cannot verify historical data edits. A new installation must account for the four columns and review table before claiming parity. Review any changed fingerprint independently. Never substitute the rehearsal for a Prisma migration. |
| Concurrent tabs | Frontend 2cfa204 discards a draft and disables the stale support menu when another tab signs out or changes user. Two Chromium runs with the actual menu, synthetic accounts and a local test API each recorded two reads, no stale writes and no account crossover. |
| Browser policy | The isolated menu passed a policy limiting scripts and connections to the same origin. The UAT API preflight returned 204 with the exact testing origin, credentials enabled and a CSP header. The original testing frontend lacked a CSP header. The corrected PR preview passed the browser checks above. |
| Write protection | Both intake and operator actions require JSON and a trusted browser origin or a bearer credential for clients without an origin. The normal JWT guard remains required. A loopback Nest HTTP harness with a synthetic principal and stub service accepted two valid requests and rejected ten requests with untrusted or missing origins or simple form content types. |
| Queue and delivery | Staging holds nine pending fixtures, two confirmed transfers and ten audit events. The fixed fixture cutoff excludes these older records. Both timer stages returned clear. AutoSend remains enabled as fallback. No new mail was sent in this check. A transfer provides no evidence of resolution. |
| Automated checks | 23 support, contact and session tests, 15 employer access and API tests, 11 service and request guard tests, five retention and alert tests. Frontend type checking passed. |

### Release decision

1. Review the seven PRs in the order below. Use the baseline commands in [backend operations](https://github.com/jobfynder-admin/jobFynder-BE-nestJS/tree/2fb4ea06/scripts/support-uat). A new migration requires a new comparison.
2. Use the approved schedule, private roster and 90-day retention procedure. Confirm individual permissions before enabling intake. The shared inbox backup has acknowledged the drill. No backup is authorized for restricted access by default.
3. Repeat preview checks after any rebase or deployment. Check separately enabled add-ons. Keep provider identity, automatic forwarding, external knowledge base and publication disabled. No production authorization is implied.

## Earlier browser review on 29 December 2026

**Browser tenant switching passed.** An employer who owned A and belonged to B used the switch endpoint in a signed-in Chromium session for A to B to A. The access endpoint confirmed owner, member and owner. One idempotency key returned one personal receipt throughout. In the same browser after logout, the owner of B saw only B's receipt. Switching to A and reading A's access returned 403. A forged organization header did not expose the other receipt. Both reviewer queues and a cross-account claim returned 404. Both post-logout receipt checks returned 401. The app has no tenant picker. The test invoked the existing organization API from the browser and used the UI for authentication and logout.

The hosted testing frontend tried four legacy chat script GETs, blocked by the test harness. Its zero-request check failed. The release frontend at 92a67fe ran locally against the scoped staging API. Its support dialog showed only the correct receipt after switching users, with zero provider requests. That run covers the fix for cookie-restricted logout. An earlier run cleared the UI but left bearer access alive. The updated logout sends the current session credentials through the existing endpoint. All 20 targeted frontend tests passed.

**Backup escalation passed.** The staging timer checks every 15 minutes. It reports pending requests at 30 minutes and unclaimed requests at 60 minutes. Both notices use the same approved mailbox. AutoSend accepted a count of one for backup review. The owner confirmed inbox delivery and backup acknowledgement. An immediate repeat suppressed both notices. After removing the two disposable receipts, both checks returned clear. No separate staff access was granted. Gmail SMTP still rejected authentication.

**Cleanup verified.** Zero active logins, sessions, memberships or test receipts remained for the two browser identities. The staging API returned to c30cdf7b with health 200 and intake 404. The staging frontend was never replaced for this test. Keep the timer active on UAT only.

**Migration audit.** Of 141 history rows, five had rolled back. Of 136 completed rows, 123 matched current Git files byte for byte and 12 matched historical Git files. All 124 repository migrations were present by name. Eleven historical entries are additional and one current file has different bytes from the original. A fresh PostgreSQL 17 database applied all 124 checked-in migrations. A transaction on that database reproduced all 54 observed catalog entries from the recovered schema changes and rolled back. The ledger stayed at 124. One completed company migration has no verified source. The 54 schema comparisons below establish the observed structure. They cannot attest to historical data edits. Preserve the ledger and require either a checksum-matched original or approval of a new baseline before rollout.

## Earlier staging checks on 29 December 2026

These results supersede the earlier manual alert and tenant gaps. Keep the original staging API and frontend in place. The support timer operates independently.

- **Tenant isolation passed at the service layer.** Two employer organizations (PRO and NONE), their owners and one recruiter used the same idempotency key. Only the authenticated sender determined receipt ownership. Forged organization and sender fields had no effect. After moving the recruiter between organizations, each account still saw its own receipt. All 12 attempts to list ordinary or restricted queues and six claim attempts were denied. Rollback left no synthetic organizations, users or receipts. This exercised the hosted database and service, with synthetic principals supplied directly. Browser membership switching and billing add-ons were outside this run.
- **Unattended alert accepted.** At 18:49 UTC the timer sent a count of four aged fixtures through AutoSend. The next invocation suppressed the duplicate. Applying the fixed fixture boundary returned clear. The timer is enabled every 15 minutes with a 30-minute age threshold. The earlier two email drills had confirmed inbox delivery. This scheduled check has provider acceptance only. Primary SMTP returned 535. Keep fallback enabled until a credential owner resolves authentication. Verify duty acknowledgement and backup escalation separately.
- **Schema comparison passed.** Live table definitions, review constraints and indexes agreed with the post-migration snapshot. Replaying the recovered changes on the earlier company table matched 54 catalog entries, including 36 company columns, 11 review columns, four indexes including the primary key and three constraints. An existing synthetic row retained the expected defaults. The disposable replay rolled back. The historical ledger has one completed step. Preserve the original checksum. Exact source and any historical data edits remain unverified. A fresh environment still requires reviewed migration history reconciliation.
- **Verification passed.** Backend build, five service tests against disposable PostgreSQL, two retention tests and two notification tests. Run the [staging operations procedures](https://github.com/jobfynder-admin/jobFynder-BE-nestJS/pull/148) for configuration, failure recovery and rollback. Production remains on hold.


## Earlier hosted follow-up on 29 December 2026

**Hold production activation.** These checks supersede the earlier paid-account and inbox gaps. The first rehearsal below covers operator transfers. This second run covers requester behavior on the updated consent flow.

| Synthetic role | Active plan | Touch submission and reopen | Desktop receipt | Logged-out access |
|---|---|---|---|---|
| Consultant | consultant_plus | Pass | Pass | 401 |
| Recruiter | pro | Pass | Pass | 401 |
| Bench sales | pro | Pass | Pass | 401 |
| Employer | agency | Pass | Pass | 401 |
| Service provider | pro | Pass | Pass | 401 |

On testing.jobfynder.com the scoped build 8958eae used frontend 038cc2a with backend 148a01d restricted to test users. For each fresh account check the billing summary against the seeded subscription ID, ACTIVE status and paid entitlement source. Use non-billed UAT fixtures only. No checkout, organizational add-ons or payment processing were exercised.

Sign in with Chromium touch emulation at 390 by 844, open help, consent and submit once (201). Reopen at 360 by 800 and check receipt ownership, draft clearing and horizontal fit. Repeat retrieval separately at 1366 by 900. After OAuth logout (201), retry receipt access with the prior token (401). Across completed runs five senders produced exactly five receipts and no provider requests. Keep authenticated chat identity disabled. Physical hardware remains outside the emulated test.

The 30-minute queue check emitted SUPPORT_QUEUE_AGED for four earlier pending fixtures. An operator-run harness relayed the count and a separate synthetic recovery message through the existing mail service. SMTP failed and AutoSend accepted both. The recipient confirmed both in the approved admin inbox. The public contact draft, reply handling, primary SMTP and unattended escalation remain unverified. Before activation assign a duty owner, route the count-only warning, verify acknowledgement and exercise backup escalation.

Restored testing version 9be8ecfc and original API (health 200, intake 404). Disabled all five test logins and plans. Cleanup revoked one residual session from an interrupted run and confirmed zero active sessions for this cohort. Exclude the five additional synthetic receipts from metrics and transfers.

**Migration hold.** Repository history, 147 PR heads, local and staging SQL and available backups did not yield the recorded company migration source. Snapshot comparison recovered four added company columns and the reviews table with constraints and indexes. A local PostgreSQL 17 transaction reproduced those structures with stub parent tables and rolled back. This cannot establish historical data changes or exact source. Preserve the ledger. Require a checksum-matching original or a separately reviewed baseline reconciliation before rollout.


## Dependency order

1. [Discovery and contract #71](https://github.com/jobfynder/jobfynder-docs/pull/71).
2. [Private intake #145](https://github.com/jobfynder-admin/jobFynder-BE-nestJS/pull/145) and then [queue monitor #146](https://github.com/jobfynder-admin/jobFynder-BE-nestJS/pull/146). Reconcile migration history before any new environment. Keep write access off while validating staffing.
3. [Retention review #147](https://github.com/jobfynder-admin/jobFynder-BE-nestJS/pull/147) follows #146. This separate operator command has no runtime hook. Use the 90-day interval guard from #148 before any review. Leave the application switch unset except for an explicitly authorized run.
4. [Staging operations #148](https://github.com/jobfynder-admin/jobFynder-BE-nestJS/pull/148) follows #147. Keep the timer confined to UAT.
5. [Fallback interface #101](https://github.com/jobfynder-admin/jobFynder-FE-vite/pull/101) targets dev-duplicate. Enable the menu only after protected API, staffing and recovery checks. Review [handover #72](https://github.com/jobfynder/jobfynder-docs/pull/72) before pilot.
6. Check the base of each stacked PR after its parent merges. Re-run tests after any rebase. Merging does not grant permission to deploy.

## End-to-end rehearsal

The staging run used testing.jobfynder.com and the UAT API. Cloudflare testing version 2a27d564 was based on frontend 2a8cced with a synthetic-only menu guard. Backend 8c011269 restricted new intake to five synthetic IDs and scoped the two reviewer lists to three additional test IDs. This run used the normal migrated public schema. Earlier isolated-schema results are historical. No tenant permissions, actual staff, real customer accounts or paid entitlements were changed.

| Step | Evidence |
| --- | --- |
| Public help | Mobile-width login help, Consultant search, no personal history and a contact draft link passed. The initial cold browser runs timed out at login. Fresh sessions succeeded. |
| Five roles | Consultant reported a bug, recruiter chose billing, bench sales submitted an idea, employer used trust, service provider used marketplace. Each saved a distinct receipt and reopened it at 390 pixels after desktop submission at 1366 pixels. The first consultant receipt was reused after correcting a test selector. The focus outline cleared the close button. |
| Sign-out | Reused the browser across roles. Fresh subject, no earlier receipt visible, and no attempted chat or feedback-provider requests from the fallback UI. External browser requests were blocked during this sequence. Revoked API access returned 401. |
| Access | Anonymous requests returned 401. Ordinary accounts had no operator rights. Attempts to read or claim across the trust boundary returned 404. Only the claimant could see the body. A forged sender and organization did not change ownership. |
| Replay and redaction | Two concurrent requests with one key produced one additional bug receipt. An operator saw the redaction marker instead of the synthetic password. Invalid category and negative page returned 400. |
| Ordinary transfer | A separate signed-out test harness sent a synthetic correlation marker to the isolated guest chat. The operator verified the exact marker in the test inbox before confirming the actual reference. No signed-in customer data went to the widget. This tests manual reconciliation, not customer replies or an automated API. |
| Product review | A competing claim returned 409. The lead released the idea and a backup reclaimed it. A de-identified test item was created on the admin-only board. Anonymous access returned 403. The backup confirmed its actual reference. |
| Transfer history | Both requesters saw Transferred and no provider reference. Each case had claim, release, claim and confirm events. Repeat confirmation and release returned 409. Trust was claimed and released only by the restricted reviewer. No escalation was invented. |
| Rollback | Restored testing version 9be8ecfc and the original API build. Health returned 200 and the support route reverted to 404. Cleared the eight test passwords and verification flags. Six synthetic receipts and ten audit events survived. Two transfers, three pending ordinary items and one pending restricted item remained. Exclude these fixtures from service metrics and do not transfer them. |

Final frontend 038cc2a adds clearer consent, asynchronous availability, transfer wording and email-draft handling after the hosted run. These changes passed local checks. A localhost-only SMTP sink received the synthetic subject and body using a replacement test recipient. That initial local check used no external mailbox. The UI opens the user's mail client. It does not deliver email itself.

## Acceptance scope

| Spec | Result or boundary |
| --- | --- |
| A01–A03 | Five hosted roles, desktop and mobile widths, public help and account switching passed. Local active-plan evidence is in the [role matrix](README.md). Hosted paid touch emulation passed in the follow-up. Hardware remains unverified. |
| A04–A06 | Personal access, role separation, redaction and replay passed. No organization or staffing object is accepted as authority. Service-level tenant isolation passed. Browser API switching passed in the final review. Add-on coverage remains open. |
| A07–A08 | Private receipt persistence with providers disconnected, error and retry tests, keyboard focus, Escape and mobile layout passed. Backup delivery and acknowledgement passed. Physical hardware was outside the agreed emulation scope. |
| A09–A11 | Manual private idea transfer passed. Native sign-in only. No SSO or webhook endpoint enabled. Live public voting, moderation and authenticated widget identity are outside this launch configuration. |
| A12–A13 | Restricted queue separation and text-only intake passed. No file upload. Restricted staff follow-up requires a designated reviewer. |
| A14–A17 | Surveys, Dittofeed, Hermes automation and automatic engineering publication excluded. Use the reviewed manual escalation template in operations. |
| A18–A21 | Checked API bounds, quota, revoked access, rollback and no automatic provider traffic. Cross-tab and request guard tests passed. The recovery document policy passed on the PR preview. Coverage is recorded in operations. |
| A22–A23 | Lead and backup exercised via synthetic accounts. Human training and editorial review remain open. Counts above describe the test cohort only. No provider resolution or response metric is inferred. |

## Repeatable checks

Use disposable fixtures. In the frontend run npx vitest run HelpHub consultantSupport contactDraft logoutSession employerAccess employerApi employer-overview and npx tsc -p tsconfig.app.json --noEmit. Thirty-eight frontend tests passed. In the backend set SUPPORT_TEST_DATABASE_URL only to a disposable database with the support migration. Run npm test -- --runInBand src/user-settings/support.service.spec.ts src/user-settings/support-write.guard.spec.ts and node --test scripts/support-retention.test.mjs scripts/support-uat-alert.test.cjs. Eleven service and guard tests and five separate retention and alert tests passed. Build the backend before running the alert tests. Without the disposable URL the database tests skip.

For manual UAT, repeat each table row in order. Require a new receipt before transfer, inspect both destination and local history for duplicates, and stop on an ambiguous result. Verify sender status in a separate signed-in session. Preserve counts, build IDs and sanitized evidence. Keep account mappings, test credentials, operator screenshots and provider references out of public repositories.

[Operations](../CUSTOMER-SUPPORT-OPERATIONS.md) · [Retention review](RETENTION.md) · [Provider limitations](hosted/PROVIDERS.md)
