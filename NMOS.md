# NMOS

NMOS lets a broadcast control system find each engine connect its streams, and see whether they work. Anyway Route is an NMOS node: IS-04, IS-05, and from 0.1.0-beta.6 IS-08, IS-09 and IS-12. It is **off** until you ask.

## Turn it on

```
anyway-route run --nmos                                  # port 3212
anyway-route run --nmos --nmos-registry 192.0.2.50:8010  # with your registry's address
```

Without `--nmos-registry` it looks for a registry by multicast DNS. With none on the network it announces itself directly.

## What a controller sees

| NMOS | Anyway Route |
|---|---|
| Node, Device | The engine |
| Sender | Each send |
| Receiver | Each pair of outputs: "Out 1-2", "Out 3-4" |
| Channel mapping (IS-08) | Every single channel: which one plays on which output, and which input goes into which channel of a send |

Connect by giving a Receiver the Sender's description, or its ID when a registry is used. A change made here appears on the routing page, and the other way round.

**No controller at hand?** Anyway Control has [one for a terminal](https://github.com/Anyway-Audio/anyway-control/wiki/NMOS-in-your-program#a-controller-for-a-terminal), in its source.

**A second path** (ST 2022-7) can be set too, from 0.1.0-beta.5, if the engine has a [second interface](Redundant-routes). It must be the same stream's.

## Is it working?

Each Sender and each Receiver has a status that a control system can read and follow (IS-12, with BCP-008): the link, the packets, the clock, the stream, and one for all of it. It gives the cause in words, and counts lost and late packets.

**What the engine cannot measure is never shown as healthy.** It reads "partially healthy", with a message that starts "Not measured:".

## Settings of the plant

At its start the engine reads the plant's settings (IS-09), if somebody serves them. It takes over one thing: how often it reports to the registry. If the plant has another clock domain, you get an alert, and nothing is changed.

## Who may connect

This computer, its subnet, and networks you add with `--nmos-allow 198.51.100.0/24`. A control page in a browser needs `--nmos-allow-origin http://192.0.2.60:8080`.

**There is no TLS and no login.** Anyone who may connect can change the routing.

## Tested with

- AMWA's testing tool, on one computer:

  | | Pass | Fail |
  |---|---|---|
  | Finding devices (IS-04-01, -03) | 49, 17 | 0 |
  | Connecting (IS-05-01) | 61 | 0 |
  | Finding and connecting (IS-05-02) | 51 | 4 |
  | Channel mapping (IS-08-01, -02) | 32, 41 | 0 |
  | System settings (IS-09-02) | 4 | 0 |
  | Status, receivers and senders (BCP-008-01-01, -02-01) | 98, 94 | 0 |
  | The control protocol (IS-12-01) | 98 | 26 |

  The 26 fail because a control system cannot set labels here. [The record](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.7/docs/hardware-test-results.md) says why, for each.
- Sony's open-source `nmos-cpp` registry.
- No commercial controller yet.

## Not built

Logins and encryption (IS-10, BCP-003), receiver capabilities (BCP-004-01), and a registry found by unicast DNS. There is no registry in Anyway Route. One to try is [in Anyway Control](https://github.com/Anyway-Audio/anyway-control/wiki/NMOS-in-your-program#try-the-registry).

**Our answers, requirement by requirement:** [the statement](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.7/docs/conformance/nmos.md) for 0.1.0-beta.7. 64 yes, 24 partly, 15 no. They are our own: nobody outside has checked them.

The detail: [docs/nmos.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/nmos.md).
