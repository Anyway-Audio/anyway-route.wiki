# Anyway Route

Anyway Route lets you route network audio from a web page: click where a sent channel meets an output, and that computer plays it. Each computer stores its own routes and brings them back by itself after a restart or a pulled cable.

It works with AES67 streams, including those of Dante devices in AES67 mode.

![The routing page: sends down the side, receives along the top](images/routing-matrix.png)

**Newest release: 0.1.0-beta.6.** It is a beta: it works, and it will change.

> **New in 0.1.0-beta.6**
>
> - **When the computer that leads the clock goes, the others play on.** Before, they could fall silent for minutes, on a network with no other clock.
> - **Change how many channels a send has,** and it is right again within 0.3 seconds. Before, it was garbled for good on the computers that played it.
> - **The page starts with the device you are on,** and says [who runs an older version](Use-the-routing-page#below-the-matrix).
> - **NMOS:** a control system can route [single channels](NMOS#what-a-controller-sees), and see [whether each stream works](NMOS#is-it-working).
> - **Little memory?** Try [`--profile small`](Run-the-engine#small-devices).
>
> **Do you come from 0.1.0-beta.3 or older?** Update all your engines together: an old one is 25 ms out of step with a new one. And [take out `MemoryHigh=`](Run-the-engine#memory-limits), if you set it.
>
> Everything that changed, and the known limits: [CHANGELOG](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.6/CHANGELOG.md). (0.1.0-beta.4 is on crates.io only.)

## Start here

| I want to... | Page |
|---|---|
| Install it | [Getting started](Getting-started) |
| Make a route and hear it | [Your first route](Your-first-route) |
| Learn the whole page | [Use the routing page](Use-the-routing-page) |
| Send what programs play | [The sound card](The-sound-card) |
| Hear a Dante device | [Your first route](Your-first-route), then [Dante and other AES67 devices](https://github.com/Anyway-Audio/anyway-stream/wiki/Dante-and-other-AES67-devices) |
| Understand the clock, and its alarms | [Clocks and alarms](Clocks-and-alarms) |
| Survive a failed network | [Redundant routes](Redundant-routes) |
| Open the firewall, set the switch | [Firewalls and switches](https://github.com/Anyway-Audio/anyway-stream/wiki/Firewalls-and-switches) |
| Watch it with Prometheus | [Monitoring](Monitoring) |
| Use it in a broadcast plant | [NMOS](NMOS) |
| Fix a problem | [Troubleshooting](Troubleshooting), [FAQ](FAQ) |
| See what has been tested | [Compatibility](Compatibility) |
| See what is being built | [In development](In-development) |

## Read this before you rely on it

- **There is no login.** Anyone on your network can change the routing. Use it on a network you trust. Anyway Control 0.1.0-beta.8 has [secure control](https://github.com/Anyway-Audio/anyway-control/wiki/Secure-control), but Anyway Route does not use it yet, so no update protects your engines today.
- **Only one kind of hardware has played its sends:** the Dante AVIO adapter. See [Compatibility](Compatibility).
- **It does not control Dante devices.** Pointing a Dante receiver at a stream still needs Dante Controller.
- Windows has an installer to try. It is not supported yet.

## The family

Anyway Route is one part of [Anyway Audio](https://anyway.audio). [How the products fit together](How-the-products-fit-together).
