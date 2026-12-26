# Redundant routes (ST 2022-7)

A receive can take the same stream over two networks. If one fails, the audio goes on. Now and then you may hear a short trace.

**Status:** tested inside one computer only. Not yet on two real networks, nor with another maker's sender.

What it is, and how to wire it: [Redundant streams](https://github.com/Anyway-Audio/anyway-stream/wiki/ST-2022-7-redundancy).

## 1. The sender

It must send the stream twice. An Anyway Route send goes out once only. `anyway send --secondary-interface` sends twice, and so do ST 2022-7 devices.

## 2. The engine

Give it both networks:

```
anyway-route run --interface eth0 --second-interface 198.51.100.20
```

`--second-interface` takes the address, not the name. As a service, put both in its options: [Run the engine](Run-the-engine#give-the-service-options). Without the flag, both paths come in on the first network.

## 3. The route

Make the route as always.

- **The stream announces both paths:** the engine takes both by itself.
- **It does not:** open the engine on the page. Under **Receives**, type the second address in **Path 2**, as `239.69.1.2:5004`.

## 4. Test it

Pull one cable while it plays. The audio goes on. Now and then you may hear a short trace. The history says `path 1 down` or `path 2 down`. Put it back, then pull the other.

## Good to know

- The two paths may differ by up to 10 ms.
- A pair adds 10 ms of delay under PTP.
- `path 2 down: what it brings disagrees with path 1` means the second address carries another stream.
- The clock runs on the first network only.
- When one of two paths goes, the audio goes on; see [When something fails](When-something-fails#two-paths-are-not-always-without-a-trace) for what we heard. A stream timed from its own packets (no PTP) keeps its pitch when a path is lost or comes back (from 0.1.0-beta.7). The lost path is back by itself when it returns.
- NMOS can set the second path, from 0.1.0-beta.5. It must be the same stream's.
- The engine takes a second path only from a sender whose packets are those of the first.
