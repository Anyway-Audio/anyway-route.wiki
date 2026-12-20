# Getting started with Anyway Route

Anyway Route lets you patch network audio from a web page: you pick a stream on the left, pick a computer on the right, and that computer plays it. It works with AES67 devices, including Dante devices with AES67 turned on.

> **Before the first release.** These steps install a published release. Anyway Route's first release (0.1.0-alpha.1) is being prepared; until it is on the [releases page](https://github.com/Anyway-Audio/anyway-route/releases), the install command says that no release has a build yet.

## What you need

- A computer to run it on, connected to your audio network **by an Ethernet cable** (Wi-Fi works for trying it, not for sending audio).
- Something to hear: the computer's own speakers or headphone output, or a USB audio interface plugged into it.
- Something to listen to: a Dante or AES67 device on the same network, or a second computer running Anyway Route.
- A phone, tablet or computer with a web browser on the same network, to open the routing page.

## Pick your computer

| Computer | How well it works today | Guide |
|---|---|---|
| Raspberry Pi 4 or 5 (Raspberry Pi OS, 64-bit) | Runs as a service and serves the routing page. Playing audio on a Pi has not been tried yet. | [raspberry-pi.md](Install-on-a-Raspberry-Pi) |
| Linux desktop or laptop (Ubuntu 22.04 or later, Debian 12 or later, Fedora) | Runs, serves the page and finds the other engines. Playing a Dante device's stream on Linux has not been tried yet. | [linux.md](Install-on-Linux) |
| Mac with Apple silicon (M1 or later) | Has received a Dante device's AES67 stream. The program is not signed by Apple yet, and macOS may ask for permission to use the local network. | [macos.md](Install-on-a-Mac) |
| Windows 10 or 11 (x86-64) | **Not supported yet.** It has only been run in tests on one computer, never on a real network. Try it only if you want to help find what breaks. | [windows.md](Install-on-Windows) |
| Intel Mac, 32-bit Raspberry Pi OS, Raspberry Pi 3 or older | No ready-made program. | |

Then: [Your first route](Your-first-route): open the page, see your devices, make a route and hear it.

## Things to know first

- **There is no login.** Anyone on your network can open the routing page and change the routing. Use it only on a network you trust.
- It is early software (alpha). Tell us what went wrong, or right, in [GitHub issues](https://github.com/Anyway-Audio/anyway-route/issues).
- To update it later, run the same install command again. To remove it, see the end of your computer's guide.


This page mirrors [docs/getting-started/README.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/getting-started/README.md) in the repository; if they differ, the repository is right.
