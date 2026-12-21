# Anyway Route

Anyway Route is an open way to patch audio between AES67 devices and have the patch stay put.

AES67 says how audio is carried over a network. It does not say how a receiver is told what to listen to, or that it should remember. In practice that part comes from a closed product. Anyway Route is the open version of it. It is part of Anyway Audio, and was called Cielo until it was renamed.

## What it is made of

- **An engine** that runs in every endpoint. It holds that endpoint's subscriptions, stores them in a patch file, and gets each stream back by itself after a restart or a pulled cable, with no controller running.
- **A controller app** (working name Limoncielo). It does not exist yet.
- **A written definition** of the behaviour, with a conformance test. Planned, not written yet.

Control is AES70 throughout. Any AES70 controller can patch an Anyway Route engine.

## Status: alpha

**The engine runs, and serves a routing page any browser on the network can open.** The `anyway-route` program receives AES67 streams and plays them to one sound device (not yet checked by ear), sends streams from one sound input device, is patched over AES70, remembers the patch in a file and brings each stream back after a restart.

What it does not do yet, from the README:

- It sends from a sound device's input, or, with `--card virtual`, from what programs play to its sound card (on Linux through PipeWire; on a Mac the Anyway Card, from 0.1.0-alpha.6).
- Sending has not been run against hardware yet.
- A subscription can have a second path (SMPTE ST 2022-7, a stream sent twice): the engine receives both and plays them as one stream. This has been tested on loopback only, not yet against a hardware sender or on two real networks.
- Following a stream to a replaced unit by the sender's identity is designed but not live. Today it follows a stream by its name.
- It runs on macOS and Linux. Its core builds on Windows, iOS and Android, but the program has not been run there.
- It has been run against one hardware sender on a small network, for an hour at the longest, on a Mac. It has never been run on Linux against a real device.
- Some AES70 details are Anyway Route's own choices and may change.

**Released: 0.1.0-alpha.6** (on the [releases page](https://github.com/Anyway-Audio/anyway-route/releases), and on crates.io). The engine serves a routing web page on port 8080, and the device core's AES70 over WebSocket on port 65001. The [Getting started](Getting-started) guides install it as a user, with one command.

**Trust: nothing on the network is checked.** There is no login. Anyone on the network can patch the engine over AES70, announce a stream, or send one. Run it only on a network you trust.

## What it will and will not do

- It will route audio between endpoints that run the engine, and receive from AES67 senders; only one Dante device in AES67 mode has been tried.
- It will not control Dante devices. Pointing a Dante receiver at a stream still needs Dante Controller.
- It is not a replacement for an installed Dante system. It is a way to add open endpoints beside one.

## Where to go

| I want to... | Page |
|---|---|
| **Install it and make a route** (Raspberry Pi, Linux, Mac, Windows) | [Getting started](Getting-started) |
| Build it from source | [Build from source](Build-from-source) |
| Write or understand a patch file | [Write a patch file](Write-a-patch-file) |
| Run the engine | [Run the engine](Run-the-engine) |
| Patch it from a controller | [Control it over AES70](Control-it-over-AES70) |
| Fix a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |
| Learn the words | [Concepts](Concepts) |
| See the other two projects | [How the three fit together](How-the-three-fit-together) |
| Help | [Contributing and help wanted](Contributing-and-help-wanted) |

## Links

- Repository: <https://github.com/Anyway-Audio/anyway-route>
- README: [README.md](https://github.com/Anyway-Audio/anyway-route/blob/main/README.md)
- Reference docs: [docs/](https://github.com/Anyway-Audio/anyway-route/tree/main/docs)
- Changes: [CHANGELOG.md](https://github.com/Anyway-Audio/anyway-route/blob/main/CHANGELOG.md)
- Security reports: [SECURITY.md](https://github.com/Anyway-Audio/anyway-route/blob/main/SECURITY.md) (privately)
- Licence: GNU Affero General Public License 3.0 or later from the first release; source published before the change stays under the Mozilla Public License 2.0. Commercial licences: [COMMERCIAL.md](https://github.com/Anyway-Audio/anyway-route/blob/main/COMMERCIAL.md)

Draws on: [README.md](https://github.com/Anyway-Audio/anyway-route/blob/main/README.md), [CHANGELOG.md](https://github.com/Anyway-Audio/anyway-route/blob/main/CHANGELOG.md).
