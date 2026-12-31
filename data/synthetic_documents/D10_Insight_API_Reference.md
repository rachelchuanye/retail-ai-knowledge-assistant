# RV-Insight API Reference

D10   /   RV-Insight   /   v2.0   /   PUBLIC

RetailVision AI    /    Fictional product documentation

## D10.1 Request a traffic export

POST /v2/traffic/exports creates an asynchronous CSV job. The client needs reports.write for the requested store.

- **store_id** — Required string, for example S102.
- **start_date and end_date** — Inclusive business dates in YYYY-MM-DD format. Limit the interval to 31 dates.
- **entrance_id** — Optional exact door identifier. Omit to include every mapped door.

Example body

```json
{"store_id":"S102","start_date":"2026-05-01","end_date":"2026-05-31"}
```

HTTP 202 returns a job_id. Acceptance does not mean the file is ready.

## D10.2 Poll job status

GET /v2/traffic/exports/{job_id} requires reports.read for the original store. Poll at intervals of at least 5 seconds.

- **queued** — The job is waiting.
- **running** — The service is calculating the report.
- **ready** — The response includes download_url and expires_at.
- **failed** — Inspect error_code before issuing another request.

Example response

```json
{"job_id":"job_17","state":"ready","download_url":"https://files.example.invalid/job_17","expires_at":"2026-06-03T01:00:00Z"}
```

## D10.3 Handle export errors

An invalid request does not create a job. Keep the request identifier when contacting support.

- **403 STORE_SCOPE** — The caller lacks access to the selected store.
- **422 RANGE_LIMIT** — The inclusive date interval exceeds 31 days. Split it without overlapping dates.
- **429 RATE_LIMIT** — Wait for the Retry-After interval in seconds.
- **410 LINK_EXPIRED** — Create a new job. A download link lasts 24 hours.

Do not keep polling an expired download URL. A new job can reflect revisions to provisional totals.

## D10.4 Read a CSV row

For the daily traffic export, rows are grouped by business date, store and entrance. Counts are non-negative integers.

- **business_date** — Store-local date determined by the configured boundary.
- **store_id and entrance_id** — Text identifiers. Preserve leading zeroes.
- **in_count and out_count** — Directional crossings, not unique people.

Example

```csv
business_date,store_id,entrance_id,in_count,out_count
2026-05-11,S102,007,27,21
```

The net flow for this row is six. The row cannot establish occupancy at opening time.
