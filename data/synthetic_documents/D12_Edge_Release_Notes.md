# RV-Edge Release Notes

D12   /   RV-Edge   /   v1.0   /   PUBLIC

RetailVision AI    /    Fictional product documentation

## D12.1 Legacy capacity baseline

Version 1.0 supports a single line-crossing rule per stream at 15 fps. These figures apply to uniform profiles on one appliance.

- **2MP** — 16 simultaneous analytics channels.
- **4MP** — 8 simultaneous analytics channels.
- **6MP** — 4 simultaneous analytics channels.

Do not use the current datasheet to size a unit still running 1.0.

## D12.2 Source registration

The v1.0 inventory holds 20 camera profiles. Registration and concurrent processing have separate limits.

- **Registered** — A saved profile with connection information.
- **Active** — A stream currently assigned to an enabled analysis task.

Registering 20 cameras does not grant 20 concurrent analytics slots.

## D12.3 Legacy media

The v1.0 validated decoder profile uses H.264 at 15 fps.

- **Video** — Use H.264. H.265 is unsupported in 1.0.
- **Transport** — Use RTSP over TCP for the validated configuration.

Confirm the stream codec before replacing an appliance. D01 documents the later decoder.

## D12.4 Offline behavior

The legacy outbound buffer holds 500 pending events. The oldest pending event is dropped when a new arrival exceeds capacity.

- **During an outage** — Check queue depth on the appliance.
- **Recovery** — Pending records are sent oldest first.

Buffer capacity counts events, not minutes. Outage duration alone cannot establish whether records were lost.
