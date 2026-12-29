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
| ClickConnector lifetime allowance | Verified by owner only | Spec §17 confirms six agents and twelve connections. Workspace usage unknown. Reserve unused capacity. |
| Widget, identity verification, reset, mobile and CSP | Unknown | [Widget docs](https://kb.clickconnector.com/articles/chat-widget-api-fc89e0-b4c0b) do not establish account security. Use Help Center and contact route. |
| Conversation API, attachments, tags, webhooks, signing, limits, retries | Unknown | Manual transfer only. No SDK, callback, polling, automatic retry or provider status inference. |
| KB, domain, AI, routing, hours, CSAT | Unknown | [Channel guide](https://kb.clickconnector.com/articles/what-is-a-channel-connection-fc89e0-440af). Existing guides and human review. |
| ProductLift lifetime plan | Verified by owner only | Public GET https://feedback.jobfynder.com/ returned HTTP 200, ProductLift generator, Jobfynder roadmap, native login, /t/wish-list and /t/updates. |
| Voting rights, moderation, private boards, SSO, widget, API, webhook and quotas | Unknown | [Developer docs](https://www.productlift.dev/developers/) describe product capabilities only. Use native login and private review. |
| Dittofeed | Unknown deployed version | src/notifications/dittofeed-dispatch.service.ts exists. No outbound events or duplicate acknowledgments. |

GTM owner must record dated, redacted workspace plan and permissions before enabling provider automation. Engineering owns secrets in server secret management only. No new provider keys required. Privacy owner must approve retention, deletion, holds and provider data settings before launch. Proposed 90 days for closed text is unapproved. No raw transcripts, uploads or marketing exports.
