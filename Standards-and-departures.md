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
| AMWA IS-08 | Implements it. A new send always has inputs, never none |
| AMWA IS-09 | Reads the settings at its start. Serves none |
| AMWA IS-12, BCP-008-01, BCP-008-02 | Implements them. What cannot be measured reads "partially healthy". A control system cannot set labels |
| BCP-003 (TLS, authorization), IS-10 | Not built |
| AES67 PTP default values | It uses Anyway's own defaults. It has no flag for the standard's yet |
| ST 2022-7 | Receives class A. Does not send twice |
| AES70 | Two classes of its own beside the standard ones. Their numbers may change before 1.0 |

**NMOS, requirement by requirement:** [the statement](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.6/docs/conformance/nmos.md) for 0.1.0-beta.6. 64 yes, 24 partly, 15 no, each with its evidence.

What the AMWA tool said, test by test: [docs/hardware-test-results.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/hardware-test-results.md).
