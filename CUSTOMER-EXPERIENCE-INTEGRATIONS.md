# Customer experience integrations

> [Current private intake release review](support-uat/RELEASE.md) supersedes prior pending checks. Both manual transfers passed. Authenticated ClickConnector identity stays disabled.

## Audit and dependency order

Reviewed remote bases and open PR inventory on 29 December 2026. No launch date confirmed.

* jobFynder-BE-nestJS main c3008ab. Reuse src/user-settings, auth-core JwtAuthGuard, CurrentUser, apiResponse and Prisma. SafetyService and UserReport require a target person. Keep them for person reports. ResumeFeedbackItem is resume-specific. MessengerOutbox publishes chat events, not private intake. Do not route through billing, storage, employer team permissions or notifications. The report-feedback and notification PR stacks are separate. Add one personal, text-only receipt row that doubles as the manual queue, with audited operator actions. Accept no tenant or object identifiers.
* jobFynder-FE-vite dev-duplicate c480453. Reuse src/pages/landing/help-center.tsx, /contact, private/userInfoDropdown.tsx, ui/dialog and api/apiClient. main d97c030 has an older ClickConnectorWidget, absent from active source on dev-duplicate. Do not revive automatic identity or embed scripts. Keep Messenger unobstructed.
* hermes main 065401a. app/resume_builder/feedback.py handles resume feedback. No support dependency. Keep prompt_runtime out of intake. Later use asynchronous sanitized recommendations only.
* jobfynder-docs main 8eb09452. links/jobfynder-links.json names the portal. FOUNDATION and JOBFYNDER-HERMES-COMM-CANONICAL.md guide reuse. No dedicated support contract located.

Review this register first, then API and migration, then account menu and portal, then operator rehearsal and release evidence. Keep switches off until approved.

## Evidence and limits

| Area | Status | Evidence and fallback |
|---|---|---|
| ClickConnector license | Verified in Billing and Subscription, Dec 29 | Jobfynder primary site. Activated AppSumo Tier 2 Team+, six seats, twelve connections, unlimited chats and chatbot messages, Support Kit and portal brand removal. Engage Kit explicitly excluded. Do not infer AI credits. |
| Workspace capacity | Verified UI | User Management shows one user, three groups active. New Channel shows four more available. Do not infer remaining allowance by subtracting configured channels from twelve. Verify consumption before provisioning. |
| Widget and KB | Verified controls only | Live Chat active, dashboard widget installed and Help Center live. Online hours, domain allowlist and embed controls present. The workspace links to https://jobfynder.helpcenter.guide/ (HTTP 200). Consultant and Bench Sales starter guides contain sample editor text. Online Hours displayed Select Timezone and empty Monday and Saturday times. Publication review, signed identity, reset, isolation and CSP remain unverified. Use /help-center, /contact?topic=sign-in for recovery help and /submit-feedback for feedback. Support drafts use the approved shared inbox. General /contact remains separate. |
| ClickConnector API and webhooks | Verified settings only | Apps and Integrations exposes API documentation and Webhook Subscriptions. Unknown ticket scopes, attachment access, delivery guarantees, signature, retry limits, restricted queues, CSAT and AI charges. No API request, widget or receiver enabled. [Widget docs](https://kb.clickconnector.com/articles/chat-widget-api-fc89e0-b4c0b) and [channel guide](https://kb.clickconnector.com/articles/what-is-a-channel-connection-fc89e0-440af). |
| ProductLift license | Verified in Billing, Dec 29 | AppSumo activated. Screen says 2 / 4 activated. No inference about seats or feature quotas. GET https://feedback.jobfynder.com/ returned HTTP 200, Jobfynder roadmap with /t/wish-list and /t/updates. |
| Portal and sign-in | Verified controls | Manage boards, admin-only visibility, prioritization and inbox visible. Built-in login enabled. Standard JS SDK selected, server-signed JWT option visible. Use native sign-in. Do not assume verified SSO enabled. Boards shows public Roadmap, Wish list and Updates. Declined is admins only. Wish list accepts guest posts with manual approval. Voting buttons are enabled and voting without login is unchecked. Real moderation and vote transactions remain untested. |
| ProductLift API and webhooks | Verified controls | API & webhooks offers scoped credentials and board event selection. No webhook endpoints configured. No credentials created or copied. Quotas, authorization and signature validation untested. [Developer documentation](https://www.productlift.dev/developers/). |
| Dittofeed | Unknown deployed version | src/notifications/dittofeed-dispatch.service.ts exists. No outbound events or duplicate acknowledgments. |

Account review was read-only. No vendor secrets, SDK or new subscriptions required. GTM controls channel membership. Engineering owns server secrets. Ordinary intake text has an approved 90-day interval from independently verified closure. Follow the [controlled review procedure](support-uat/RETENTION.md) for holds and exceptions. Separate provider copies, backup policy and deletion authorizations remain outside this rule.

The active frontend still mounted a retired chat script in src/root.tsx. Disconnect it and its logout hook, preserve historical code pending owner review. Avoid copying any legacy identity configuration.

## P0 contract and configuration

Apply backend [145](https://github.com/jobfynder-admin/jobFynder-BE-nestJS/pull/145) before [monitor 146](https://github.com/jobfynder-admin/jobFynder-BE-nestJS/pull/146) and frontend [101](https://github.com/jobfynder-admin/jobFynder-FE-vite/pull/101). Keep dev, isolated UAT and production separate. For each environment use a different database and operator identities. Start with these values.

```dotenv
# API only
SUPPORT_INTAKE=false
SUPPORT_ALERT_MINUTES=0
SUPPORT_OPERATOR_IDS=
SUPPORT_TRUST_IDS=
# Frontend build only
VITE_SUPPORT_HUB=false
VITE_PRODUCTLIFT=false
VITE_CLICKCONNECTOR_KB=false
```

Set SUPPORT_ALERT_MINUTES to an approved age in minutes (1–43200) to check pending rows every 15 minutes, including during a write pause. Zero disables the check. Route count-only warnings through existing logging and deduplicate across replicas. Use comma-separated internal user UUIDs in each server list. Confirm membership with the support lead and security owner independently. Never supply these lists to Vite. Run npm run prisma:generate and npm run prisma:migrate:deploy against the approved environment after backup. Inspect migration 20261229090000_support_intake first. It adds SupportIntake, SupportAction, indexes and one foreign key between the new tables. No customer data backfill. Set SUPPORT_INTAKE=true only after staffing. Rebuild FE for flag changes.

Keep VITE_CLICKCONNECTOR_KB off until the existing hosted articles pass editorial review. The link is fixed to the verified HTTPS origin with no referrer. VITE_SERVER_URL is the API origin. Include /api exactly once in each client path. Existing JWT guard and response envelope apply. No new public POST, cross-origin permission, scripts or webhook.

| Operation | Inputs and result |
|---|---|
| POST /api/support/intakes | UUIDv4 key, category from IntakeDto, subject 1–100, description 1–3000, optional allowlisted area only with consent. Never submit user, organization, URL, file, headers or related object. Account and role come from the guard. Sender, category and key identify a replay. Ten new submissions per rolling 24 hours including trust. |
| GET /api/support/intakes?page=0 | Own items, operator and trust flags. Twenty per page. Receipt contains id, category, created, updated and delivery. No text or provider history. |
| GET /api/support/intakes/queue?trust=false&done=false&page=0 | Separate allowlists. Oldest first. Includes action history. Text and sender only for the current claimant before completion. Use done=true for transferred items. |
| POST /api/support/intakes/{id}/actions | claim, release or confirm in action. Confirm requires reference containing 1–90 letters, digits, underscores or hyphens. Atomic claim and audit. Unique reference per destination. Conflicts require reconciliation. |

Queue rows begin in needs_review. No provider worker runs. Confirm changes delivery to delivered only. No provider resolution state, case mirroring or inferred closure. Jobfynder shows a local receipt once. No email, Hermes, Dittofeed or GitHub side effects. Do not collect raw diagnostic dumps. Redaction is best effort. Do not enable intake until retention, deletion, hold handling and restricted access are approved. No purge is scheduled. [Manual retention review](support-uat/RETENTION.md) uses a separate operator command with no default policy.

Test with a disposable PostgreSQL database only. Apply the additive migration, set SUPPORT_TEST_DATABASE_URL to that database, then run npm test -- --runInBand src/user-settings/support.service.spec.ts. Without the test URL the database suite skips. In the frontend run npx vitest run HelpHub privateHeader and npx tsc -p tsconfig.app.json --noEmit. See [handover](CUSTOMER-SUPPORT-OPERATIONS.md) for remaining gates.
