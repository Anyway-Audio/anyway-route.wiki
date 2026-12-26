# When something fails

A cable, a switch, a clock or a computer goes in the middle of a show. What do you hear, for how long, and does it come back by itself?

- **After every cable, program and clock fault on this page the routes came back by themselves**, most within 10 seconds of the fault ending.
- **The worst case is a short cable pull on a real switch: about 22 seconds of silence after the link was up again**, with 0.1.0-beta.6. Beta.7 has a mend, not yet checked on a real switch.
- **Other routes should play on.** Mostly they did. [Here is when they did not](#when-other-routes-broke-too).

## How we measured

**The bench.** Five engines (an engine is one running Anyway Route) on one Linux computer, joined by virtual cables. Every input carries its own tone. A listener names the tone on every output every 21 ms. There is no real sound card, and its virtual switch sends everything to everybody, which many real ones do not.

**The real switch.** One Raspberry Pi 5 and one laptop, wired to one switch.

Unless a line says otherwise, the bench figures are from three rounds on a computer kept quiet for them, with **a build of 25 December: after beta.6, before beta.7**. We have no finished round of the released beta.7 to show yet.

## What fails, and what you hear

"Back after" counts from the moment the fault ends: the program runs again, or the link is up.

| What fails | What you hear | Back after | The other routes |
|---|---|---|---|
| Cable out 2 or 5 s, **real switch**, beta.6 | Silence | **About 22 s** | Not measured |
| Cable out 1 or 5 s, bench | Silence while it is out | 0.05 s | Breaks after 1 of 6 pulls |
| Cable out 5 minutes, bench | The same | 0.5 to 0.6 s | No break |
| Program killed | Silence on all it sends and plays | 2.1 to 3.2 s | No break |
| Program stopped, then started | The same | 2.2 to 3.2 s | No break |
| Program frozen for 8 s | The same | 1.4 to 1.9 s. In 1 of 6, more breaks in the 10 s after | No break while it was frozen, nor as it came back |
| The computer that leads the clock goes | Silence on its own routes only | 2.1 to 3.2 s | No break in 9 of 9. Not always so: see below |
| An Anyway sender gets a new network address | Silence on what it sends | 7 to 9 s after the change, if its device ID is found there. Beta.6: 5 minutes | No break |
| One path of a [redundant pair](Redundant-routes) | Nothing, or a short trace: [see below](#two-paths-are-not-always-without-a-trace) | It plays on | Not measured |
| Patch file (the stored routes) damaged, found at a start | Plays as before, from the copy before the last save. At most the last change is lost | At the start | Not measured |

If the patch file and its copy are both damaged, the engine starts with no routes, and says so.

## The real switch

Beta.6, one run for each time, without PTP (the shared network clock). The Pi's network chip dropped the link; nobody pulled a plug. After each, all channels were right again.

| Link off for | The Pi hears the laptop again | The laptop hears the Pi again |
|---|---|---|
| 2 s | **22.3 s** | 0.5 s |
| 5 s | **21.7 s** | 4.3 s |
| 30 s | 2.2 s | 1.6 s |
| 6 min | 4.3 s | 3.8 s |
| 65 min | 5.5 s | 5.5 s |

In the short runs the link itself took about 3 s more to come up. So the 2 s pull was about 27 s of silence in all.

**Our reading of the cause, not proven:** a switch forgets who asked for a stream when the cable goes, and asks again only later. After a long pull, beta.6 asked anew by itself. After a short one it did not.

Beta.7 asks as soon as the link is back. On virtual cables, with a switch that does forget, sound came back after 0.5 to 1.3 s, where beta.6 took up to 16 s. That is another set-up than the table's: do not compare 16 with 22.

## When other routes broke too

- **Up to beta.5,** on a network with Anyway computers only, a computer that left could take the others with it. In 7 of 10 departures, of 25 s to 65 minutes, routes that had nothing to do with it broke again and again. In the 5-minute ones they were silent for 174 to 262 s. The cause is mended in beta.6.
- **Beta.6, 18 rounds on a computer not kept quiet:** other routes broke in 4 of 54 losses of the clock's leader, and in 2 of 36 absences of 5 minutes. Five of these six were in one round.
- **Two earlier builds of 25 December, three rounds, not kept quiet either:** in 5 of 9 losses of the leader, and in 4 of 6 absences of 5 minutes.

We have not shown the cause of these later ones. In the quiet rounds there were none, with beta.6 or with the build in the table. So "no break" holds for a quiet computer only.

## Two paths are not always without a trace

A pair takes the same stream twice, and plays on when one path goes. We compared it sample by sample, without PTP, with paths 0 to 25 ms apart:

- **Losing a path:** 88 of 96 times nothing changed. Seven times the sound was altered for 2 to 9 ms, once here and there over half a second. There was no silence.
- **A path coming back:** 86 of 96 times nothing changed. Three times there were 2.5 to 4.7 ms of silence. Seven times it was altered with no silence, twice here and there over 2 to 3 s.
- **In the three quiet rounds,** with the coarser listener, the sound changed each time a path was stopped at the sender when the two were 4 or 9 ms apart, and never when they were 0 or 25 ms apart. We do not know why that is more often than in the finer run.

The finer run was with an earlier build of 25 December. A mend for the pitch of pairs without PTP came later and is in beta.7. We have not repeated the runs.

A pair costs 10 ms more delay with PTP. An Anyway Route send goes out on one path only.

## What it does on purpose

- **It plays on when the clock is lost,** by the last known time, and warns.
- **It stays silent rather than play a device it knows to be another one.** [How Route decides who plays](How-Route-decides-who-plays).
- **It starts again by itself.** If its main work stands still for 30 s, the program ends itself. As a Linux system service it is started again 1 s later.

## A bad network

With 1 packet in 1,000 lost, breaks were heard in every round, on the routes from that computer only. Route does not repair lost packets; only a second path fills them.

## What we do not know

- Whether the mend in beta.7 works on a real switch.
- What a power cut does to a computer running Route. We have only killed the program.
- How a pair behaves on two real networks.
- What a real cable pull does on Windows. On a Mac we did two, with an early build: the engine received again by itself, but nobody listened. The mend in beta.7 was tried on neither.
- Why our first one-hour run, on real hardware, lost 1.3 s of packets in one gap.

## Try it yourself

Play a steady tone. Pull the receiver's cable for 2 s, wait until it plays, then pull it for 30 s. Time the silence from the moment the link light is back.

[Tell us](https://github.com/Anyway-Audio/anyway-route/issues) the two times, the version, and the maker and model of the switch. Leave out addresses and names you want to keep private.

Records: [hardware test results](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.7/docs/hardware-test-results.md), [change log](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.7/CHANGELOG.md), [running as a service](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.7/docs/service.md). The bench's own records are not public.
