# Hosted private support smoke test · 29 December 2026, 13:01 UTC

> [Latest staging and provider results](PROVIDERS.md) supersede the earlier pending checks below. Both synthetic deliveries confirmed. Keep authenticated widget identity disabled.

Automated Chrome used one browser session on testing.jobfynder.com with uat.jobfynder.com. Only those origins were allowed for web requests. Five new synthetic accounts signed in through the UI. Each login returned HTTP 200 and the expected user ID and role. Each started with empty history. Each POST returned 201 and a distinct receipt. History returned 200 and showed the same receipt after reopening at mobile width without horizontal overflow. After closing an unsaved draft and logging out, each subsequent user saw a blank subject and none of the preceding receipt IDs. All five logouts returned to login. A database count confirmed one needs_review entry per row.

| Role | Category | 1366 × 900 | 390 × 900 |
| --- | --- | --- | --- |
| CONSULTANT | bug | [Submit](uat-CONSULTANT-1366.png) | [Reopen](uat-CONSULTANT-390.png) |
| RECRUITER | billing | [Submit](uat-RECRUITER-1366.png) | [Reopen](uat-RECRUITER-390.png) |
| BENCH_SALES | idea | [Submit](uat-BENCH_SALES-1366.png) | [Reopen](uat-BENCH_SALES-390.png) |
| EMPLOYER | trust | [Submit](uat-EMPLOYER-1366.png) | [Reopen](uat-EMPLOYER-390.png) |
| SERVICE_PROVIDER | marketplace | [Submit](uat-SERVICE_PROVIDER-1366.png) | [Reopen](uat-SERVICE_PROVIDER-390.png) |

## Scope and rollback

Cloudflare testing Worker version 20ab8251 (c3a05a9 based on 9bd0154) limited menu access to synthetic test addresses on the testing hostname. Backend 8c01126 temporarily enabled intake for five fixture IDs only. The support SQL ran in schema support_uat_heger with matching Prisma mappings. Candidate migration status listed historical database migrations missing from the checkout, including 20261229120000_company_profile_and_reviews. Reconcile that history and rehearse normal migration deployment before release. No shared migration records changed. Unauthenticated intake returned 401 during the exercise.

Restored Worker 9be8ecfc and original API build c3008ab6. Health returned 200 and the intake endpoint returned its previous 404. Cleared all five passwords and email verification flags. The synthetic rows and isolated schema remain in UAT for review. Do not transfer those requests. No production changes.

## Open checks

The mobile focus outline touches the close control. Check on physical devices. This run did not exercise operator transfers, hosted paid plans, or provider traffic. ClickConnector showed automatic form submission tracking enabled. Keep the live widget disconnected. The [widget API](https://kb.clickconnector.com/articles/chat-widget-api-fc89e0-b4c0b) describes identify, setUser and resetSession. Server-verified identity remains unconfirmed. ProductLift showed the existing portal with public and admin boards. No isolated destination was confirmed for either service.

Before enabling integrations, confirm an isolated connection with form tracking off and an isolated ProductLift board with notifications contained. Verify signed identity using the provider-approved method, send one synthetic item per channel, record provider references, log out and switch accounts in the same browser. Confirm no previous chat, attributes or history appear. Keep the release blocked until these checks pass.
