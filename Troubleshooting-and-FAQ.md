# Troubleshooting and FAQ

Anyway Route has no separate troubleshooting document. This page collects what the README, the AES70 notes and the patch-file notes say. For anything about the audio, the clock or the firewall, see the [Anyway Stream wiki](https://github.com/Anyway-Audio/anyway-stream/wiki): Anyway Route is built on it.

## The engine will not start

- **"A second engine on the same patch file."** The store is locked. Stop the other engine, or use `--patch` for a different file. A leftover `patch.toml.lock` may be deleted when no engine runs.
- **The AES70 port is in use.** Pick another with `--port`.
- **It starts with an empty patch.** The file could not be read: it is damaged, it was written by a newer Anyway Route, or it contradicts itself (two subscriptions on one output, a repeated id, a channel of 0, two sends with one group). The history says why. It never saves over such a file. Fix the file, or move it aside.

## A subscription says "missing"

The engine is looking for a stream of that name. Is the sender running? Does its session name match exactly? Was it announced on this network (SAP, or a DNS server with `--dns-server` and `--dns-domain`)? Does the interface you gave to `--interface` reach it? When the sender comes back, the line changes by itself.

## A subscription says "conflict"

Two sources on the network carry the same stream name. The engine stays with the one it is receiving and says so. It does not move to the second source.

## A send does not go out

- **Not wired.** A send is refused on Wi-Fi, and on a link whose kind the system does not say. Use a wired interface, or start the engine with `--send-on-wifi` (the send is then on the engine's own clock and marked high latency).
- **No clock.** A send is timed by PTP. With `--no-serve` and no other PTP clock on the network, its sends wait. Use `--send-own-clock` to time them by the engine's own clock.
- **No input device.** A send needs a sound input device (`--input-device`).
- **PTP ports.** PTP binds UDP 319 and 320, which needs the privilege to bind ports below 1024.
- **Address conflict.** Another origin announces a stream at the send's group. Re-pick it over AES70.
- Sending has not been run against hardware yet, so report what you see.

## Audio drops out

A gap in which audio was not played for 20 ms or more is written to the history as a `dropout:` line. The counters (`scripts/bench.py ADDR counters`) show received, lost and dropouts. What has been run is listed in [docs/hardware-test-results.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/hardware-test-results.md). For network causes (multicast, IGMP, switches, Wi-Fi), see the Anyway Stream wiki's troubleshooting page.

## Can I use Dante Controller?

Not to patch Anyway Route. Anyway Route is patched over AES70. Anyway Route does not control Dante devices: pointing a Dante receiver at a stream still needs Dante Controller.

## Which controller can patch it?

Any AES70 controller, in principle. In practice only the repository's `scripts/bench.py` (AES70py) has been used. See [Control it over AES70](Control-it-over-AES70).

## Is it secure?

No login, and nothing on the network is checked. Run it only on a trusted network. Report a vulnerability privately, as [SECURITY.md](https://github.com/Anyway-Audio/anyway-route/blob/main/SECURITY.md) says.

## Can I downgrade?

A patch file saved by this version is version 2. An Anyway Route that only knows version 1 cannot read it. Stop Anyway Route and copy `patch.toml.v1` over `patch.toml`. Whatever was added since is lost. See [Write a patch file](Write-a-patch-file).

Draws on: [README.md](https://github.com/Anyway-Audio/anyway-route/blob/main/README.md), [docs/aes70.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/aes70.md), [docs/patch-file.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/patch-file.md), [docs/hardware-test-results.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/hardware-test-results.md).
