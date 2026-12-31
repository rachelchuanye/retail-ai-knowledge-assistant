# RV-Insight Support FAQ

D15   /   RV-Insight   /   v2.0   /   EMPLOYEE

RetailVision AI    /    Fictional product documentation

## D15.1 How do we tag a disputed report?

Use the simulated employee case category VIOLET-26 for a report dispute involving a late event. Keep the customer-visible response focused on the business date.

- **Capture** — Record the export time and event timestamp.
- **Compare** — Check provisional status and the time of the next refresh.

Record the result of a fresh export in the case. Do not infer permanent data loss from one stale CSV.

## D15.2 What does an empty interval mean?

Check the employee source timeline before classifying a blank period.

- **No heartbeat** — Assign internal code IRIS-17 and verify the feed.
- **Heartbeat present** — Check whether an entrance mapping changed during the interval.

An absent feed and a verified count of zero have different meanings. Preserve the gap in the incident record.

## D15.3 Which sample should support retain?

Use one event per disputed door and interval in the fictional support worksheet.

- **Minimum sample** — Record event ID, source ID, business date and observed direction.
- **Exclude** — Do not attach customer video, credentials or complete payloads.

Attach the selected sample to the existing case. A second sample is useful only when it illustrates a different symptom.

## D15.4 When should a case be closed?

Resolve the discrepancy against a fresh report using the same store, door, direction and business date.

- **Matched** — Record the new export job ID and comparison result.
- **Unresolved** — Route the case to the internal reporting queue ORCHID-53.

A successful file download does not demonstrate that totals match. Include the observed difference in the case notes.
