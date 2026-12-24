# How the products fit together

This page is for every Anyway product. Each does one job, and can be used alone.

| Product | Its job | Newest release |
|---|---|---|
| [Anyway Stream](https://github.com/Anyway-Audio/anyway-stream/wiki) | **The audio.** Sends and receives AES67, keeps time with PTP | 0.1.0-beta.14 |
| [Anyway Control](https://github.com/Anyway-Audio/anyway-control/wiki) | **The control.** AES70: lets a program read and change a device | 0.1.0-beta.12 |
| [Anyway Route](https://github.com/Anyway-Audio/anyway-route/wiki) | **The routing.** Puts both to work: a web page, and an engine that remembers | 0.1.0-beta.6 |
| [Anyway Clock](https://github.com/Anyway-Audio/anyway-clock/wiki) | **The time.** Makes a Raspberry Pi the network's clock | None yet |
| [Anyway Base](https://github.com/Anyway-Audio/anyway-base) | **The shared parts,** for programmers. Nothing to install | 0.1.0-beta.14 |

## In one picture

```
     your browser, or any AES70 or NMOS controller
                        |
                        |  control: AES70  (Anyway Control)
                        v
     an Anyway Route engine on each computer
     (keeps its own routes)
                        |
                        |  audio: AES67    (Anyway Stream)
                        v
     Dante devices in AES67 mode, other AES67 devices,
     other Anyway computers
                        ^
                        |  time: PTP
                        |
     the best clock on the network:
     a Dante device, a grandmaster, or Anyway Clock
```

## Which one do I want?

| I want to | Take |
|---|---|
| Route audio from a web page | Route |
| Play a computer's sound to the network | Route |
| Test a network, or record a stream, from a terminal | Stream |
| Send audio to another site over a VPN | Stream: [Links between sites](https://github.com/Anyway-Audio/anyway-stream/wiki/Links-between-sites) |
| Write a program that sends or receives audio | Stream |
| Build or control an AES70 device | Control |
| Give the network one good clock | Clock, or any PTP grandmaster |

You do not install Stream or Control to use Route. They are built in.

## Who depends on whom

- Route is built on Stream and Control. 0.1.0-beta.6 still has Stream 0.1.0-beta.13 in it, not the newest, and Control 0.1.0-beta.12.
- Control uses one shared crate, for finding devices.
- Stream needs neither Control nor Route.
- Clock sets up and watches linuxptp and chrony. It works with any AES67 network.
- Base holds the crates that more than one product needs. Stream takes them from there since 0.1.0-beta.9, Control since 0.1.0-beta.8, and Route since 0.1.0-beta.5. Clock moves over with its next release.

## The crates of Anyway Base

`anyway-dns`, `anyway-stream-proto`, `anyway-ptp-servo`, `anyway-conformance`, `anyway-clock-discipline`, `anyway-link-core`, `anyway-http` and `anyway-trust`. What each does: [its README](https://github.com/Anyway-Audio/anyway-base#readme).

## What none of them does

- They do not control Dante devices.
- They do not encrypt audio or control, and have no login. Use a network you trust. (Programmers can build a device with Control's [secure control](https://github.com/Anyway-Audio/anyway-control/wiki/Secure-control). No Anyway program has it yet.)
