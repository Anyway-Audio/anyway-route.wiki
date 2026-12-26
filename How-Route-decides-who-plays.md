# How Route decides who plays

Two devices have one name, or a stranger takes an address. Whose sound do you get, and will you be told?

**The rule: silent with an alert, rather than the wrong device.** The exception is a spare: a device of the same name may take over, with an alert.

This page describes 0.1.0-beta.7. It is not a security feature: see [Where it can still be wrong](#where-it-can-still-be-wrong).

## What a route remembers

- **The stream's name.**
- **The address it came from.**
- **For an Anyway computer, its device ID:** 16 random bytes, made once and kept in a file. Engines find it by DNS-SD, the way computers list themselves on a local network.

Dante and other AES67 devices have no such ID. Route knows them by name and address only.

Devices also *announce* their streams: "this name, from this address". The table depends on who announces what.

## Who plays

| What happens | What you hear | What the page says | What it waits for |
|---|---|---|---|
| The device goes, and comes back at its address | Silence, then the device | "no packets" while it is away | Nothing |
| It comes back at another address | An Anyway computer: the device, within seconds. Any other: silence | Who sends now | Its ID, found at the new address. Otherwise your press, or up to 5 minutes |
| A spare with the same name takes its address, and states no ID | The spare | "unit replaced" | Nothing |
| A device with another ID takes its address | Silence, as a rule | "silent, not playing another device" | Your press |
| A device with another name takes its address | Silence | The same, with both names | The right device, or your press |
| Two devices of one name, and the one you picked is alive | The one you picked | "another source has this name" | Nothing |
| The one you picked goes | The other one | "unit replaced" | Later, the other plays on until you pick again |
| The engine restarts, with two of one name | The one you picked, if it is heard within 2 s. Otherwise the other | "unit replaced" if the other plays | For 5 minutes from the start, Route goes back to the one you picked once it has sent for 2 s |
| A new sender in the known one's place, which nothing announces | Silence, then the new sender | Who sends, then "unit replaced" | 35 s, or your press |
| A send loses some channels | The channels that are left | "channels not sent", with their numbers | The channels |
| Packets come in another format than announced | Silence | "format mismatch" | A description that fits |

The buttons are explained in [Is it still the same device?](Use-the-routing-page#is-it-still-the-same-device)

## Where the times come from

- **35 s:** devices repeat their announcements about every 30 s. After 35 s, a new sender has had time to say who it is.
- **5 minutes:** a device that loses power cannot say goodbye. Its last announcement is kept for 300 s, or longer if it announces rarely.

**This has a price.** After you swap or rename a unit, an output may be silent for 35 s, or for up to 5 minutes. One press ends it, if somebody is there to press.

## When somebody else announces your device

Up to beta.6, another host's announcement in your device's name could move or silence its route until the device announced itself again. From beta.7 it changes nothing for a stream that the device announces itself. This stops mistakes, not somebody who means harm.

Some streams are announced only by another host, a gateway. Those still play, and the history names the gateway.

## How we checked

**In simulation.** Tests build random networks in which devices move, are renamed and lose power, and check who is played. They found real faults. One is not mended: a wrong device played, once in 3,000 networks with many restarts.

**By the sound, on a bench.** Five engines on one computer, virtual cables, a different tone on every input, and a program that listens to every output. The results were the same in beta.5 (one run) and in three rounds with a build from the day before beta.7:

| Test | Result |
|---|---|
| Another device takes a gone one's address | Silent for the 60 s we listened. The alert said only "no packets", not who was there |
| Two devices of one name, the first one goes | The other played after 2.8 s, with "unit replaced" |
| A device is renamed while it plays | Silent until the route was pointed at the new name, then right after about 0.4 s |

We found no wrong source in any of these runs. The rules changed again after that build, so **this is not a result for the released beta.7.**

The listener has a limit. Of wrong tones planted on purpose, it found 92 of 100 that lasted 1 ms, and all 100 that lasted 5 ms. A shorter one could have been missed.

## Where it can still be wrong

- **Somebody who means harm.** These rules stop mistakes, not forgery, and there is no login. Use a network you trust.
- **Devices without an ID.** A stranger with the same name at the same address counts as a spare. We can only tell you once it plays. If the old unit lost its power, the alert can come later than the sound.
- **A takeover with no gap.** A device that takes address, name and group (the stream's multicast address) at once cannot be told from the one before.
- **Another device that came while the engine was off.** It is heard after the start, until DNS-SD has found it, and it alone, for 3 s.
- **A rare case with no rule yet,** the one from the simulation. Two devices share a name, and Route goes back from one to the other's known address. Another device there may play.
- **Channels go by number.** If a send loses its first channel, the others move up, and may play in the wrong place. The alert tells you to check.
- **Some format changes are not noticed:** another sampling rate, or a format whose packets are just as long, until the device announces it.

Two faults of beta.6 are mended in beta.7. After a restart, the wrong one of two devices with one name could play. And a stranger that had been refused was played after a restart, with no alert.

This list is not complete. We know of a few more rare cases in which the wrong device may play, found in simulation, and are working on them.

## Three habits that avoid most of this

1. **Give each device its own name.**
2. **Do not run two computers from one disk image** without [giving one a new ID](Troubleshooting#two-computers-show-as-one).
3. **When you swap a unit, look at the alert and press its button.**
