# Getting started

## You need

- A computer on your audio network, **by cable**. Wi-Fi is fine for trying it, not for sending.
- Speakers, headphones or an audio interface on that computer.
- Something to listen to: a Dante or AES67 device, or a second computer with Anyway Route.
- Any browser on the same network.

## Pick your computer

| Computer | How well it works today | Guide |
|---|---|---|
| Raspberry Pi 4 or 5, 64-bit system | Runs as a service, sends and receives. Playing on a sound device there has not been recorded yet | [Raspberry Pi](Install-on-a-Raspberry-Pi) |
| Linux: Debian 12+, Ubuntu 22.04+, Fedora, RHEL 9 family, Arch, Alpine | Runs, and plays other Anyway computers. Playing a Dante device there has not been recorded yet | [Linux](Install-on-Linux) |
| Mac with Apple silicon | Has played a Dante device's stream | [Mac](Install-on-a-Mac) |
| Windows 10 or 11, x86-64 | **Not supported yet.** To try only | [Windows](Install-on-Windows) |
| Intel Mac, 32-bit Pi, Pi 3 or older | No ready-made program. [Build from source](Build-from-source) | |

## The short version

Raspberry Pi, Linux or Mac, in a terminal:

```
curl -fsSL https://raw.githubusercontent.com/Anyway-Audio/anyway-route/main/scripts/install.sh | sh
```

It downloads the newest release, checks it, starts it as a service, and prints the routing page's address. Open that address. Then make [your first route](Your-first-route).

## Good to know

- **Bookmark the address with numbers**, such as `http://192.0.2.10:8080/`. The names (`anyway.local`) do not open on every phone or browser.
- Every Anyway Route computer serves the same page, showing the whole network. Open any one.
- There is no login. Use a network you trust.
