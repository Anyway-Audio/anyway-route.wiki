# Anyway Route

Anyway Route lets you route network audio from a web page: click where a sent channel meets an output, and that computer plays it. Each computer stores its own routes and brings them back by itself after a restart or a pulled cable.

It works with AES67 streams, including those of Dante devices in AES67 mode.

![The routing page: sends down the side, receives along the top](images/routing-matrix.png)

**Newest release: 0.1.0-beta.7.** It is a beta: it works, and it will change.

> **New in 0.1.0-beta.7**
>
> - **Plan your routes, then press TAKE** to change them all at once. Every page opens LOCKED. [Edit and take](Edit-and-take).
> - **Every sound output of a computer is in the grid:** its Speakers, and each other one. A pulled one is silent and red, and nothing plays in its place. [Sound outputs](The-sound-card#sound-outputs). Not heard yet on a real Mac or Windows computer.
> - **The right device plays, or it is said.** Of two sends of one name the picked one plays; a [spare plays](Troubleshooting#a-spare-plays) and says so.
> - **A send that loses channels plays on** with those that are left.
> - **A device whose address changes** is followed within seconds, where its receivers were silent for 5 minutes. A cable out for a moment costs about a second.
>
> **Before you update:** update all computers together. Every page opens LOCKED, the desktop too. On Linux with `--no-speakers`, [start this version once with it](The-sound-card#linux) before you take it out. The patch file becomes version 6 once a computer's sound outputs are known, and an older Anyway Route refuses it: the file as it was is kept beside it ([going back](Write-a-patch-file#going-back-to-an-older-version)).
>
> **Do you come from 0.1.0-beta.3 or older?** Update all your engines together: an old one is 25 ms out of step with a new one. And [take out `MemoryHigh=`](Run-the-engine#memory-limits), if you set it.
>
> Everything that changed, and the known limits: [CHANGELOG](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.7/CHANGELOG.md). (0.1.0-beta.4 is on crates.io only.)

## Start here

| I want to... | Page |
|---|---|
| Install it | [Getting started](Getting-started) |
| Make a route and hear it | [Your first route](Your-first-route) |
| Learn the whole page | [Use the routing page](Use-the-routing-page) |
| Plan routes, then take them at once | [Edit and take](Edit-and-take) |
| Send what programs play | [The sound card](The-sound-card) |
| Hear a Dante device | [Your first route](Your-first-route), then [Dante and other AES67 devices](https://github.com/Anyway-Audio/anyway-stream/wiki/Dante-and-other-AES67-devices) |
| Understand the clock, and its alarms | [Clocks and alarms](Clocks-and-alarms) |
| Survive a failed network | [Redundant routes](Redundant-routes) |
| Know what happens when a cable or a computer goes | [When something fails](When-something-fails) |
| Know what has been wrong with it | [Faults we found](Faults-we-found) |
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
- **Nearly all of it is written by an AI.** [How it is made, and what checks it](How-it-is-made-and-tested).

## The family

Anyway Route is one part of [Anyway Audio](https://anyway.audio). [How the products fit together](How-the-products-fit-together).
