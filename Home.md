# Anyway Route

Anyway Route lets you route network audio from a web page: click where a sent channel meets an output, and that computer plays it. Each computer stores its own routes and brings them back by itself after a restart or a pulled cable.

It works with AES67 streams, including those of Dante devices in AES67 mode.

![The routing page: sends down the side, receives along the top](images/routing-matrix.png)

**Newest release: 0.1.0-beta.5.** It is a beta: it works, and it will change.

> **New in 0.1.0-beta.5**
>
> - **On Linux, sends no longer fall silent for a second.** Please update if a computer sends more than one stream from a sound card. [What it was](Troubleshooting#all-sends-fall-silent-for-a-second-linux).
> - **A route never plays another device's sound.** If its device is gone and another uses the address, it is silent, and says so. When it is not sure, [one press settles it](Use-the-routing-page#is-it-still-the-same-device).
> - **The page is faster in large systems,** and shows [live levels](Use-the-routing-page#levels), a tree of the whole system, and the path of one sound.
> - **Playing takes about half the work** for the computer. Measured on one Linux machine.
> - **An update leaves a running engine alone,** on Linux. You choose [when it changes over](Install-on-Linux#look-after-it).
> - **The history says when a sound device stopped for a moment,** and when a stream arrives but does not play.
>
> **When you update:**
>
> - **Update all your engines together.** One of 0.1.0-beta.3 or older is 25 ms out of step with one of this version.
> - **Did you set `MemoryHigh=` for the service?** [Take it out](Run-the-engine#memory-limits). The engine can fall silent for good.
>
> 0.1.0-beta.4 is on crates.io only. It has no programs to download, and all that it brought is in 0.1.0-beta.5. Everything that changed: [CHANGELOG](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.5/CHANGELOG.md).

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
- **Only one kind of hardware has played its sends:** two Dante AVIO adapters, for a minute. See [Compatibility](Compatibility).
- **It does not control Dante devices.** Pointing a Dante receiver at a stream still needs Dante Controller.
- Windows has an installer to try. It is not supported yet.

## The family

Anyway Route is one part of [Anyway Audio](https://anyway.audio). [How the products fit together](How-the-products-fit-together).
