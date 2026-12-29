# Customer experience integrations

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
| Widget and KB | Verified controls only | Live Chat active, dashboard widget installed and Help Center live. Online hours, domain allowlist and embed controls present. The workspace links to https://jobfynder.helpcenter.guide/ (HTTP 200). Consultant and Bench Sales starter guides contain sample editor text. Online Hours displayed Select Timezone and empty Monday and Saturday times. Publication review, signed identity, reset, isolation and CSP remain unverified. Use /help-center and /contact. The latter opens email to leadership, no confirmed support delivery. |
| ClickConnector API and webhooks | Verified settings only | Apps and Integrations exposes API documentation and Webhook Subscriptions. Unknown ticket scopes, attachment access, delivery guarantees, signature, retry limits, restricted queues, CSAT and AI charges. No API request, widget or receiver enabled. [Widget docs](https://kb.clickconnector.com/articles/chat-widget-api-fc89e0-b4c0b) and [channel guide](https://kb.clickconnector.com/articles/what-is-a-channel-connection-fc89e0-440af). |
| ProductLift license | Verified in Billing, Dec 29 | AppSumo activated. Screen says 2 / 4 activated. No inference about seats or feature quotas. GET https://feedback.jobfynder.com/ returned HTTP 200, Jobfynder roadmap with /t/wish-list and /t/updates. |
| Portal and sign-in | Verified controls | Manage boards, admin-only visibility, prioritization and inbox visible. Built-in login enabled. Standard JS SDK selected, server-signed JWT option visible. Use native sign-in. Do not assume verified SSO enabled. Boards shows public Roadmap, Wish list and Updates. Declined is admins only. Wish list accepts guest posts with manual approval. Voting buttons are enabled and voting without login is unchecked. Real moderation and vote transactions remain untested. |
| ProductLift API and webhooks | Verified controls | API & webhooks offers scoped credentials and board event selection. No webhook endpoints configured. No credentials created or copied. Quotas, authorization and signature validation untested. [Developer documentation](https://www.productlift.dev/developers/). |
| Dittofeed | Unknown deployed version | src/notifications/dittofeed-dispatch.service.ts exists. No outbound events or duplicate acknowledgments. |

Account review was read-only. No vendor secrets, SDK or new subscriptions required. GTM controls channel membership. Engineering owns server secrets. Privacy owner must approve deletion, holds and provider data handling before activation. Proposed 90 days after closure is unapproved and cannot be inferred from delivery.

The active frontend still mounted a retired chat script in src/root.tsx. Disconnect it and its logout hook, preserve historical code pending owner review. Avoid copying any legacy identity configuration.
