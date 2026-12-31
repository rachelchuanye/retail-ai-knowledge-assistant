# RV-Edge Release Notes

D13   /   RV-Edge   /   v2.0   /   PUBLIC

RetailVision AI    /    Fictional product documentation

## D13.1 Decoder update

The v2.0 decoder adds H.265 alongside H.264. Verify the stream selected for analysis after an upgrade.

- **Retained setting** — Existing stream addresses remain unchanged.
- **New option** — Select an H.265 analytics profile when the recorder provides one.

Changing firmware does not change the recorder output. D01 lists the tested v2.0 profiles.

## D13.2 Source inventory

The registration ceiling increases to 32 camera profiles. The number of active analytics channels still depends on input resolution.

- **Before migration** — Export the source list and rule schedule.
- **After migration** — Compare the registered source count and inspect a live preview.

Check firmware-specific limits in D12 and D01 before consolidating stores.

## D13.3 Outbound queue

Version 2.0 expands the pending-event buffer to 2,000 records. The oldest record still leaves first when the queue is full.

- **Preflight** — Let existing pending records drain before maintenance.
- **After restart** — Verify that a new event reaches the receiver.

A larger queue reduces overflow risk during an outage. It does not guarantee delivery during an unlimited interruption.

## D13.4 Acceptance checks

Pilot the upgrade on one entrance before moving the remaining appliances.

- **Geometry** — Confirm the inward arrow against the saved reference frame.
- **Schedule** — Confirm the rule is active at the test time.
- **Receiver** — Match the new event ID to the receiver record.

Use the walkthrough in D06. If the event appears locally but not at the destination, inspect delivery before changing the rule.
