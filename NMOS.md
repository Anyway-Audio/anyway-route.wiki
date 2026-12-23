# NMOS

NMOS lets a broadcast control system find each engine and connect its streams. Anyway Route is an NMOS node: IS-04 v1.3 and IS-05 v1.1 and v1.2. It is **off** until you ask.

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

Connect by giving a Receiver the Sender's description, or its ID when a registry is used. A change made here appears on the routing page, and the other way round.

**No controller at hand?** Anyway Control has [one for a terminal](https://github.com/Anyway-Audio/anyway-control/wiki/NMOS-in-your-program#a-controller-for-a-terminal), in its source.

## Who may connect

This computer, its subnet, and networks you add with `--nmos-allow 198.51.100.0/24`. A control page in a browser needs `--nmos-allow-origin http://192.0.2.60:8080`.

**There is no TLS and no login.** Anyone who may connect can change the routing.

## Tested with

- AMWA's testing tool. The IS-04 suites pass. A few IS-05 tests fail, and [the record](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/hardware-test-results.md) says why.
- Sony's open-source `nmos-cpp` registry.
- No commercial controller yet.

## Not built

IS-08, IS-09, IS-10, IS-12, receiver capabilities (BCP-004-01), a registry found by unicast DNS, and setting a second path. There is no registry in Anyway Route. One to try is [in Anyway Control](https://github.com/Anyway-Audio/anyway-control/wiki/NMOS-in-your-program#try-the-registry).

The detail: [docs/nmos.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/nmos.md).
