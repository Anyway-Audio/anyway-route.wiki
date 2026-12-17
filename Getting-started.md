# Getting started

The shortest working example on one machine: build the engine, start it, and look at it. Cielo is built from the repository. It is not published on crates.io.

## What you need

- Rust 1.88 or later.
- A C compiler.
- On Linux, the ALSA development files. Fedora: `sudo dnf install gcc pkgconf-pkg-config alsa-lib-devel git`. Debian and Ubuntu: `libasound2-dev` in place of `alsa-lib-devel` (not tried).
- On macOS, Xcode's command line tools.
- A network interface, and its IPv4 address. Wired is best.

## Build

```
git clone https://github.com/TheChaseFiore/cielo && cd cielo
cargo build --release -p cielo-cli
```

This makes `target/release/cielo`.

## See the sound devices

```
target/release/cielo devices
```

It lists the output and input devices.

## Start the engine

```
target/release/cielo run --interface 192.0.2.10
```

Use your interface's address in place of 192.0.2.10. On a new patch, the engine:

- names the outputs from the sound device ("Out 1", "Out 2", and so on) and its inputs from the input device ("In 1", "In 2", and so on),
- gives the patch one send of inputs 1 and 2, named after the computer,
- prints where its patch file is and where AES70 listens (port 65000 unless `--port` says otherwise),
- prints each line of its history as it happens, until Ctrl-C.

At Ctrl-C every send is withdrawn, so receivers learn at once that it went.

## Patch it

Any AES70 controller can patch it. The repository's own script uses AES70py, a Python AES70 controller library (Python 3.12 or newer, with the `promise` package). See [Control it over AES70](Control-it-over-AES70).

```
scripts/bench.py 192.0.2.10 list
scripts/bench.py 192.0.2.10 add "Stage box" 1:1 2:2
scripts/bench.py 192.0.2.10 states
```

Stop the sender and the line `[1] missing` appears within a few seconds. Start it and the stream is back. Restart `cielo run` and it plays again with no further command.

## Know before you go

- The engine has never been run on Linux against real hardware. A report is welcome: see [Contributing and help wanted](Contributing-and-help-wanted).
- With a send enabled it may serve a PTP clock. See [Run the engine](Run-the-engine) before running it on a network with live gear.

Draws on: [README.md](https://github.com/TheChaseFiore/cielo/blob/main/README.md) ("State", "Try it"), [docs/patch-file.md](https://github.com/TheChaseFiore/cielo/blob/main/docs/patch-file.md).
