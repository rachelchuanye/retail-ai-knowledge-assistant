# RV-Connect Delivery FAQ

D14   /   RV-Connect   /   v2.0   /   PUBLIC

RetailVision AI    /    Fictional product documentation

## D14.1 When will Connect retry?

A timeout, HTTP 429 or HTTP 5xx starts the retry sequence. There are at most three retries after the initial attempt.

- **First retry** — Wait 10 seconds after the first failure.
- **Second retry** — Wait 60 seconds after the second failure.
- **Third retry** — Wait 300 seconds after the third failure.

The delays are relative to the preceding failure. The fourth unsuccessful attempt ends automatic delivery.

## D14.2 Does HTTP 400 trigger another request?

No. A 400 response ends delivery for this event. Review the payload contract before testing again.

- **400** — Compare required fields against D11.
- **401 or 403** — Check receiver authorization.
- **429** — This is the exception among 4xx responses and is retryable.

Use a new event to validate a configuration change. Correcting a route does not automatically resend a terminal failure.

## D14.3 Why did the receiver process an event twice?

The first response may arrive after the 3-second deadline, even if the receiver completed its work. A second attempt can carry the same event.

- **Stable key** — Use event_id to suppress duplicate business actions.
- **Diagnostic key** — Use attempt_id to distinguish HTTP attempts.

Persist the event before sending an acknowledgement. Count unique event IDs when reconciling receiver activity.

## D14.4 Why is an accepted event missing from a report?

Acceptance confirms an HTTP response only. The reporting job can still be pending, using another store or displaying an older snapshot.

- **First check** — Match the event ID and store ID at the receiver.
- **Second check** — Compare the event time against the business-day boundary.
- **Third check** — Wait one Insight aggregation cycle and regenerate the report.

If the report still differs, compare the receiver record with the mapped entrance in Insight. See D05.
