# RV-Connect API Reference

D11   /   RV-Connect   /   v2.0   /   PUBLIC

RetailVision AI    /    Fictional product documentation

## D11.1 Create a subscription

POST /v2/subscriptions requires routes.write. An accepted request creates a draft and returns HTTP 201 with a subscription_id.

- **endpoint** — One HTTPS receiver URL.
- **store_ids** — An array of 1 to 50 authorized stores.
- **events** — A non-empty subset of entry.in, entry.out and device.offline.

Example request

```json
{"endpoint":"https://receiver.example.invalid/events","store_ids":["S102"],"events":["entry.in"]}
```

## D11.2 Activate the route

POST /v2/subscriptions/{id}/activate enables a saved draft. The response is HTTP 204 on success.

- **403** — The caller lacks routes.write or access to a selected store.
- **409** — The tenant already has 20 active routes.
- **422** — The endpoint or event list is invalid.

A draft receives no live events. After activation use a new test event from a matching store. Earlier events are not automatically replayed.

## D11.3 Receive a crossing

The receiver accepts a JSON POST. Store event_id as the business deduplication key. Log attempt_id separately for troubleshooting.

- **event_id** — Stable string for the source event.
- **attempt_id** — Unique for this delivery attempt.
- **occurred_at** — Original crossing time in UTC.
- **type** — The selected event type.

Example delivery

```json
{"event_id":"ev_84","attempt_id":"at_2","store_id":"S102","type":"entry.in","occurred_at":"2026-05-11T12:10:00Z"}
```

Acknowledge persisted events with a 2xx response within 3 seconds.

## D11.4 Inspect delivery attempts

GET /v2/deliveries?event_id=ev_84 requires deliveries.read. Records are retained for 7 days.

- **pending** — The next attempt has been scheduled.
- **accepted** — A timely 2xx response was received.
- **failed** — A terminal response or exhausted retry budget ended delivery.

Example

```json
{"event_id":"ev_84","attempts":[{"attempt_id":"at_1","status":503},{"attempt_id":"at_2","status":204}],"state":"accepted"}
```

Two HTTP attempts here represent one event. See D14 for retry timing.
