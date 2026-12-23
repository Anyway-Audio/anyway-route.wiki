# About the project

Why Anyway Audio exists, how it is built, and why it has the licence it has. For every Anyway product.

## What it is for

AES67 is an open standard: any maker's device can carry audio to any other's. In practice audio over IP still comes in walled gardens. Anyway Audio exists to take them down. Profit is not what drives it.

| The problem | What we do about it |
|---|---|
| **The standard stops at the audio.** It does not say how a receiver is told what to listen to, or that it should remember. Dante devices are patched in Dante Controller, a Q-SYS system in Q-SYS Designer | Anyway Route keeps each route in the device that plays it, and sets it over AES70, an open standard. Any AES70 controller can do it. It speaks NMOS IS-04 and IS-05 too |
| **Working together is a mode, not the default.** A Dante device speaks AES67 only once that is turned on in Dante Controller | Anyway Stream speaks AES67, ST 2110-30 and -31 and ST 2022-7. Anyway Route lists every Dante device by name. It does not control them |
| **Closed code.** Nobody outside the maker can read it, fix it, or keep it working after the maker moves on | All of it is public |
| **Small boxes in hard places.** They must come back by themselves after a power cut, a pulled cable or a split network | The patch file is written whole or not at all, with a checksum and the copy before it. A watchdog restarts the engine. The AES70 cores, the DNS code and the stream formats build with no standard library, as small devices need |
| **Clocks that bluff.** PTP picks its leader from what each clock says of itself | Every clock announces its true quality. A computer ranks itself low (priority1 250) and gives way to any clock that ranks better, unless a person pins it |
| **A computer needs a sound card** to join | Virtual sound cards for Linux and the Mac, in alpha. One for Windows is being built |

## How it is built

- **Standards, not lock-in.** AES67 for the audio, AES70 for control, PTP for time, NMOS for broadcast. Our own additions are documented in each repository.
- **Small and self-healing.** Little written to flash, bounded memory, back after any power cut. That is the aim. A power cut has not been tested on hardware yet.
- **In Rust.** Memory-safe, and with no garbage collector, so nothing stops the audio to tidy up.
- **Library first.** Each part can be built into other programs.
- **Say what is not done.** Each repository lists what is not built and what nobody has tested.

## Why the AGPL

- **Not the MPL,** which earlier releases had. It keeps changes to its own files open, but lets them be built into a closed firmware. That is the walled garden again.
- **Affero, not the plain GPL.** Network audio gear is used over the network. A changed version that people reach that way is shared too.
- **Version 3** asks for what is needed to install a changed version on a consumer device. It also lets the project keep its names out of the licence (section 7(e)).
- **"Or later"** lets the licence keep up without asking everyone again.

| Part | AGPL-3.0-or-later | Before that |
|---|---|---|
| Stream | From 0.1.0-beta.3 | MPL-2.0 from 0.1.0-alpha.3, MIT or Apache-2.0 earlier |
| Control | From 0.1.0-alpha.7 | MPL-2.0 from 0.1.0-alpha.3, MIT or Apache-2.0 earlier |
| Route | From its first release | Its source before the change stays MPL-2.0 |
| Clock | From the start | |
| Base | From the start | Crates released by Anyway Stream keep their licence |

A release keeps the licence it was published under.

## For makers

Who cannot ship AGPL code can ask for a [commercial licence](https://github.com/Anyway-Audio/anyway-route/blob/main/COMMERCIAL.md). It covers one part's own code, and the versions and the product it names. It changes nothing for anyone else, and gives its holder no say over the project. How the names may be used: [TRADEMARKS.md](https://github.com/Anyway-Audio/anyway-route/blob/main/TRADEMARKS.md). These texts, and the [contributor agreement](https://github.com/Anyway-Audio/anyway-route/blob/main/CLA.md), are drafts.
