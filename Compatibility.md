# Compatibility

What Anyway Route has been run with. Each line is what was seen once, on one small network.

**Who tested:** every result is our own. Nobody else has sent a report yet. When one comes, it will be marked "reported".

## Audio

| What | Status | Seen |
|---|---|---|
| Mac playing a Dante AVIO's stream | Tested | An hour by cable, with one gap of 1.3 s that was never explained. A minute on 6 GHz Wi-Fi |
| Mac: cables pulled | Tested | Came back by itself, for the sender's cable and its own |
| A song through Route's sound card, heard on another computer | Tested | More than once, by ear. Not measured |
| Raspberry Pi 5 sending to a Linux laptop | Tested | 58.6 minutes. 3 short dropouts, likely from the test signal's own feed |
| Restarting the sending engine | Tested | Playing again after 3.4 s |
| Linux playing a Dante device | No | |
| Two Dante AVIO adapters playing a Raspberry Pi 5 | Tested, short | Four mono streams for 60 s without a break. With a development version of 22 December, not with 0.1.0-beta.5 itself |
| Any other hardware playing an engine's send | No | |
| A power cut | No | |
| Two real networks (ST 2022-7) | No | Inside one computer only |
| Sample rates other than 48 kHz | No | |

These ran on earlier versions. 0.1.0-beta.5 itself has run in automatic tests.

## Systems

| System | Status |
|---|---|
| Debian 12 and 13, Ubuntu 24.04 (apt, desktop package) | Installs in a clean container |
| Ubuntu 22.04 (apt, `anyway-route`) | Installs in a clean container. The desktop package does not |
| Fedora 45, AlmaLinux 9 (dnf) | Installs in a clean container |
| Arch, x86-64 (pacman) | Installs in a clean container. arm64 not tried |
| Alpine 3.23 (install line) | Installs in a clean container |
| Homebrew on Linux | Installs. Needs the system's ALSA library to run |
| Raspberry Pi OS, 64-bit | Runs as a service on a Pi 5 |
| macOS, Apple silicon | Runs. The package was installed and heard by a person |
| Windows 11 | Installs and starts on one computer. Never on a real network. Not supported |
| Intel Mac, 32-bit systems | No ready-made program |

## Controllers

| Controller | Status |
|---|---|
| Firefox | Tested, by automatic tests of the page |
| AES70py, `anyway-control` | Tested |
| Another maker's AES70 controller | No |
| AMWA NMOS testing tool, `nmos-cpp` registry | Tested. See [NMOS](NMOS) |
| A commercial NMOS controller | No |

The record: [docs/hardware-test-results.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/hardware-test-results.md). Audio devices and networks: [Anyway Stream's table](https://github.com/Anyway-Audio/anyway-stream/wiki/Compatibility).
