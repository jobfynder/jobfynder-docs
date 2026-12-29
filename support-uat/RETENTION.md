# Private intake retention runbook

The owner approved **90 days from independently verified closure** for ordinary support request text. The rule covers the subject, description and optional area. It excludes restricted cases, active holds and unresolved or reopened reports. Reconfirm closure after a reopening and restart the interval from the new closure. This approval does not authorize any deletion run or production deployment. No automatic purge or attachment storage is enabled. A transferred receipt only proves a handoff. It cannot establish closure.

## Decide before processing

* Confirm the approved environment, applicable interval, privacy owner, operator authority and evidence-retention obligations. Keep database privileges limited. Preview with read-only access. Never provide operator database credentials to the browser.
* Verify the receipt and exact prefixed provider reference against the protected transfer history. Confirm the provider case is closed, has not reopened, and is outside the interval. Confirm the organization's hold register, incident requirements, unresolved deletion requests and preservation instructions with the authorized reviewer. If any information is unknown, stop.
* Restricted trust cases require separate authorized handling. Do not pass them to this utility. Escalate deletion requests to the privacy reviewer for identity checks, scope, exceptions, provider coordination and documented disposition. Pause processing on any hold. Review provider copies and backups independently before closing a request.

## Rehearse and preview

From the backend checkout containing #147 and #148, configure DATABASE_URL in the operator environment. Set SUPPORT_RETENTION_DAYS=90. The CLI in the final backend stack rejects every other interval, including shorter windows. Use the version from #148 or later that includes the approved interval check. Do not set SUPPORT_RETENTION_APPROVED for preview.

Supply one reviewed JSON object through standard input. Use canonical UTC timestamps including milliseconds. The illustration contains synthetic values. Replace the dates with the actual provider closure time and the current attestation time. Do not commit a completed review.

```json
{
  "receipt": "00000000-0000-4000-8000-000000000001",
  "reference": "support:example",
  "state": "closed",
  "closedAt": "2026-01-01T12:00:00.000Z",
  "reviewedAt": "2026-04-02T12:00:00.000Z",
  "hold": false
}
```

Run `node scripts/support-retention.mjs` with that input. Preview returns a count only. Zero can mean stale review, mismatch, hold exclusion, recent update, pending transfer or already-cleared content. Never change evidence simply to obtain a match. Invalid inputs stop the command. The review must be no older than 15 minutes by database time. The operator attests to provider state and hold status manually. The command has no access to a live legal hold register.

## Controlled application

Only after documented authorization, preview count one, independent confirmation and a final check for state changes may an authorized operator set SUPPORT_RETENTION_APPROVED=true for that invocation and pass `--apply` with the same input. Stop if the review expires. The update requires the exact receipt and reference, delivered status, an eligible age and a non-trust category. It empties subject and description and clears area. It preserves sender ID, role, timestamps, key, reference and audit trail. This is content minimization, not full account erasure.

Record the reviewer, approval record, environment, interval, count and timestamp in the protected operations log. Repeat preview should return zero. Revoke the temporary access and clear the approval switch. There is no undo command. Any restore requires authorized recovery and renewed review of prior deletion requests. Never place review files, connection details or request text in tickets or shared logs.
