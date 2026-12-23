# Standards and departures

Anyway Route is built on Anyway Stream and Anyway Control, so most of the answer is on their pages. Nobody has certified any of it.

| Standard | Where to read |
|---|---|
| AES67, ST 2110-30, ST 2022-7, PTP | [Anyway Stream](https://github.com/Anyway-Audio/anyway-stream/wiki/Standards-and-departures) |
| AES70 | [Anyway Control](https://github.com/Anyway-Audio/anyway-control/wiki/Standards-and-departures) |

## What Route adds or leaves out

| Standard | Anyway Route |
|---|---|
| AMWA IS-04 v1.3 | Implements a node. No LLDP data, no receiver capabilities |
| AMWA IS-05 v1.1, v1.2 | Implements it for RTP audio. Senders are multicast only |
| BCP-002-01, BCP-002-02 | Implements them (group hints, asset tags) |
| BCP-003 (TLS, authorization), IS-08, IS-09, IS-12 | Not built |
| AES67 PTP default values | It uses Anyway's own defaults. It has no flag for the standard's yet |
| ST 2022-7 | Receives class A. Does not send twice |
| AES70 | Two classes of its own beside the standard ones. Their numbers may change before 1.0 |

**NMOS, requirement by requirement:** [the statement](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.5/docs/conformance/nmos.md) for 0.1.0-beta.5. 30 yes, 8 partly, 9 no, each with its evidence.

What the AMWA tool said, test by test: [docs/hardware-test-results.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/hardware-test-results.md).
