# Staging migration and provider verification • 29 December 2026

**Release decision: keep authenticated ClickConnector identity off.** Retain private Jobfynder intake and manual review. No deployment to production, purchase, merge, production widget installation or provider API credential creation.

## Database

The UAT API was healthy (200). The staging PostgreSQL backup used custom format and mode 0600. Its archive catalog includes the migration ledger. No restore drill was run. The UAT host retains the archive under the restricted support test directory for the operator to rotate under the normal backup policy.

* Compared completed migration checksums to the backend repository. 122 matched directly. Eleven extra migrations from August and the earlier resume builder metadata SQL matched Git tree 2b210e4 after line-ending normalization. Revert faf741a explains the missing August directories. Do not reapply those files.
* One completed ledger entry, 20261229120000_company_profile_and_reviews (checksum prefix b306cff491), has no matching SQL in the available checkout or history. Obtain the original file from the staging change owner and verify its complete SHA-256 before treating historical provenance as closed. Five historical inactive entries were left alone. No reset, resolve, ledger edits or fabricated migrations.
* Clean candidate 8c011269 contained 124 migrations. Only 20261229090000_support_intake was pending. Standard Prisma migrate deploy applied that one migration to staging. Verified public.SupportIntake and public.SupportAction, matching migration checksum, zero pending migrations, and an idempotent second deploy. The earlier isolated smoke-test schema remains separate. No support API process or frontend was redeployed in this follow-up.
* Roll back application behavior with the intake and menu flags off. Retain the additive tables. An up-to-date Prisma status covers pending migrations and does not certify every unrelated historical change.

## Provider acceptance

| Check | Observed |
| --- | --- |
| ClickConnector | New Jobfynder UAT connection on the existing plan. Only testing.jobfynder.com allowlisted. Automatic form tracking, page activity and email notifications for new chats and messages off. The live connection was left alone. |
| Chat receipt | One synthetic message JF-UAT-CC-1229-A1 reached the Jobfynder UAT agent inbox. Matched conversation 440230-an4ye-wllut-4amzg-3rkgt. No customer data or connected customer mailbox used. |
| ProductLift | [Board 22507](https://feedback.jobfynder.com/admin/boards/22507/edit) uses the Internal Issues template. Saved and reopened as Admins only with portal menu link off. [Synthetic issue](https://feedback.jobfynder.com/p/uat-20261229-pl01-synthetic-delivery-check-oEvuKV) appeared once under Done, low priority. An anonymous GET returned 403 without the issue body. This is a manual provider receipt. No public idea was posted. |
| Isolation boundary | These are separate destinations within existing workspaces. Workspace administrators can see test records. Keep them synthetic. Neither test establishes automatic backend forwarding, webhook delivery or production approval. |

## Authentication and logout

Automated Chrome used real login on testing.jobfynder.com with separate synthetic consultant and recruiter credentials. A test harness loaded the provider-issued UAT widget after login and invoked the documented SDK methods. The deployed application does not contain this harness. No production widget, email address or Jobfynder credential was passed to the provider.

1. Consultant login returned 200. The widget greeted Alpha and displayed the previously delivered test marker.
2. The harness called resetSession before application logout. The widget frame was blank during reset. A usable anonymous view was not established, so blank content was not counted as proof.
3. Recruiter login returned 200 in the same browser. After identification the widget greeted Bravo, offered a new message and showed no Alpha name or marker. The final run also asserted no conversation list. Tested with a manual reload and again without one. Reset and logout completed for Bravo. Both passwords and verification flags were cleared.
4. **Identity is unverified.** In a fresh test browser, the same unsigned synthetic identifier restored Alpha's prior message. Client identification is insufficient authentication. The dashboard offered email OTP configuration. No signed application identity mechanism was established. Do not send real user IDs, organization data, or private conversations through this path.

Keep the test destinations separate. Require provider confirmation of server-bound identity before implementing authenticated chat. Verify a signed session, reject missing or invalid proof, then rerun account switching through application-owned logout, expiry and account changes. Confirm guest usability separately. If unavailable, retain the private intake fallback. To retire the test channels, disable the UAT widget and keep the board admin-only pending retention review. Do not delete shared history.
