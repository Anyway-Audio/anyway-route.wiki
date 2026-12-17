# Run the engine

`cielo` has two commands: `devices` and `run`.

```
cielo devices
cielo run --interface ADDR [options]
```

## Options of `cielo run`

Straight from the program's argument definitions:

| Flag | Meaning |
|---|---|
| `--interface <ADDR>` | **Required.** The IPv4 address of the interface that carries the audio. AES70 listens on it too |
| `--device <NAME>` | Part of the sound output device's name. Saved to the patch when it differs from it |
| `--input-device <NAME>` | Part of the sound input device's name, which the sends are fed from. Saved when it differs |
| `--patch <FILE>` | The patch file. Default: the place for this system |
| `--port <N>` | The AES70 port. Default 65000 |
| `--name <NAME>` | The engine's name, for a new patch. Default "Cielo engine" |
| `--domain <N>` | PTP domain, 0 to 255. Default 0. Also `--ptp-domain` |
| `--no-serve` | Only follow PTP. Never serve time, even when sending and no master is heard |
| `--send-on-wifi` | Send on a link that is not wired, on the engine's own clock, marked high latency |
| `--send-own-clock` | Time the sends by the engine's own clock, not by PTP. No PTP clock is served |
| `--dns-server <ip:port>` and `--dns-domain <domain>` | Find streams by asking a DNS server, not by multicast. Give both |

`--send-on-wifi`, `--send-own-clock`, `--domain` and `--no-serve` are for this run only and are never saved. Run `cielo run --help` to be sure of your version.

## The clock, and what it sends on the network

- A send is timed by PTP on a wired link, in domain 0 unless `--domain` says otherwise.
- A send is refused on Wi-Fi, and on a link whose kind the system does not say, unless `--send-on-wifi` is given.
- **When it sends and is alone, it serves a PTP clock.** With a send enabled, on a wired link, and no other PTP clock heard in the chosen domain, Cielo serves a PTP clock at the lowest priority (255) and yields to any other clock that appears. `--no-serve` turns that off. Then the engine only follows, and its sends wait for another clock.
- An engine with no send enabled only follows.
- A send enabled while a stream of the same PTP domain is being received does not serve until that stream is no longer joined.
- PTP binds UDP ports 319 and 320, which needs the privilege to bind ports below 1024. The engine's docs do not say how to grant it. See [Paradiso's wiki, Getting started](https://github.com/TheChaseFiore/paradiso/wiki/Getting-started) for the Linux approach used there. That has not been tried with Cielo.

On a network with other PTP gear, such as Dante devices, use `--no-serve` unless you mean the engine to serve.

Sending has not been run against hardware yet. No test has used a real sound input device, a real Wi-Fi refusal or a send timed by a real PTP lock.

## What the engine does on its own

- It stores every change in the patch file before it answers the controller.
- After a restart, it reads the patch and brings every enabled subscription and send back with no controller running.
- It gets a stream back after a power cut, a pulled cable or a readdressed network.
- It follows a stream by its name. A replacement unit that announces the same name is taken.
- It does not move a stream it is receiving to a second source that announces the same name. It says there is a conflict.
- It writes its history, one line per event, to `patch.log` beside the patch file.

## One engine per patch file

The engine locks the patch file's store when it starts. A second engine on the same patch file refuses to start and says which file.

## Where things are

- The patch file. Default places: macOS `~/Library/Application Support/Cielo/patch.toml`; Linux `$XDG_CONFIG_HOME/cielo/patch.toml` (or `~/.config/cielo/patch.toml`). `cielo run` prints it at start.
- The history log: `patch.log` beside it. Past 1 MiB it is renamed `patch.log.1`.
- AES70 listens on the interface address and port 65000.

## The history

`cielo run` prints each history line as it happens. Dropouts are lines such as:

```
dropout: 24 ms without audio from 2026-12-13T14:47:00.000Z
```

A dropout is any gap of 20 ms or more in which audio was not played. The rule is provisional and may change. See [docs/aes70.md](https://github.com/TheChaseFiore/cielo/blob/main/docs/aes70.md), "Dropouts in the history".

Draws on: [README.md](https://github.com/TheChaseFiore/cielo/blob/main/README.md), [docs/aes70.md](https://github.com/TheChaseFiore/cielo/blob/main/docs/aes70.md), [docs/patch-file.md](https://github.com/TheChaseFiore/cielo/blob/main/docs/patch-file.md), [CHANGELOG.md](https://github.com/TheChaseFiore/cielo/blob/main/CHANGELOG.md), and the clap definitions in [tools/cielo-cli/src/main.rs](https://github.com/TheChaseFiore/cielo/blob/main/tools/cielo-cli/src/main.rs).
