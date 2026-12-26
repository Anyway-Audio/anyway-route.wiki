# Compatibility

What Anyway Route has been run with. Each line is what was seen once, on one small network.

**Who tested:** every result is our own. Nobody else has sent a report yet. When one comes, it will be marked "reported".

## Audio

| What | Status | Seen |
|---|---|---|
| Mac playing a Dante AVIO's stream | Tested | An hour by cable, with one gap of 1.3 s that was never explained. A minute on 6 GHz Wi-Fi |
| Mac: cables pulled | Tested | Came back by itself, for the sender's cable and its own. [More](When-something-fails) |
| A song through Route's sound card, heard on another computer | Tested | More than once, by ear. Not measured |
| Raspberry Pi 5 sending to a Linux laptop | Tested | 58.6 minutes. 3 short dropouts, likely from the test signal's own feed |
| Restarting the sending engine | Tested | Playing again after 3.4 s |
| A Dante AVIO, through a Raspberry Pi 5, to two Dante AVIOs | Tested | 3 hours, 10.8 million packets on each line, none lost and no silence. With a test version just before 0.1.0-beta.5. Checked on the network, not at the adapters' outputs |
| The same with 0.1.0-beta.5, six lines | Tested | 16 hours, 57.6 million packets on each line, none lost and no silence. It goes on. Checked on the network |
| Any other hardware playing an engine's send | No | |
| Between a Mac, Windows 11, a Linux laptop and a Raspberry Pi 5 | Tested | 0.1.0-beta.6, all 12 directions at once, 30 minutes by cable: Anyway Route lost nothing. The Mac and Windows sent silence from Route, and a tone from the `anyway` command. No sound card there, and no PTP |
| A power cut | No | |
| Two real networks (ST 2022-7) | No | Inside one computer only |
| Sample rates other than 48 kHz | No | |

These ran on earlier versions. 0.1.0-beta.6 itself has run in automatic tests, and in this one:

**[Every route there is.](How-it-is-made-and-tested)** Five engines on one computer, joined by a virtual network: every input of each to every output of each. 1,600 of 1,600 were right. In 34 disturbances, such as an engine that goes or a network that falters, no output played the wrong device.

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
| Windows 11 | Installs, starts, sends and receives on one computer. No sound card tried. Not supported |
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
