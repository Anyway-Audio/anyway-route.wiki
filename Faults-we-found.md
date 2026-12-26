# Faults we found in our own product

The [CHANGELOG](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.7/CHANGELOG.md) names every fault we mended, in the words of programmers. Here are the worst ones in plain words, up to Route 0.1.0-beta.7 (26 December 2026). "beta.5" means Route 0.1.0-beta.5. Stream, the library that carries the sound, has its own numbers.

From 11 to 25 December we mended 95 serious faults in Route and the three code bases under it, 36 of them in Route itself. Serious means: silence, breaks, the wrong device, a crash, lost settings, a clock that lies, or a security hole. That is a lot for two weeks. We know of none that was reported from outside. The product is two weeks old, so that says little.

## How we rate a fault

A fault is worst when the product does not say it: sound is lost and the counters show nothing wrong. Such a fault [always blocks a release](https://github.com/Anyway-Audio/anyway-stream/blob/v0.1.0-beta.16/docs/SEVERITY.md). Several below were of that kind, and some played the wrong device or noise while the page said "receiving".

## The worst ones

"Bench" means several engines on virtual cables in one Linux computer, judged by the sound at their outputs.

| What you would have heard | Versions | How often, how long | What was wrong |
|---|---|---|---|
| **All sends of a Linux computer silent for a second,** then back. The log said nothing | Up to beta.4 | Raspberry Pi 5, six sends: 4 stops of about 950 ms in 16 minutes. With the mend: none in an hour | Each send waited for the sound card's thread, and kept it from running |
| **Noise for good** after a send got more or fewer channels. Shown as "receiving" | Seen in beta.3 and beta.5. Mended in beta.6 | Bench, beta.5: every time. Now right within 0.3 s (40 changes) | The receiver read the new packets in the old format |
| **The others silent for minutes** when the computer that led the clock went away. Only where all clocks are Route engines | Seen in beta.5. This cause mended in beta.6 | Bench, beta.5: in 7 of 10 departures of a computer, for 174 to 262 s in absences of 5 minutes. Beta.6: 6 of 110 departures still brought breaks, cause not shown. [More](When-something-fails#when-other-routes-broke-too) | They took old announcements of the dead leader for a living one, and gave up the lead one after the other |
| **Five minutes of silence** after a sending computer got a new address | Up to beta.6 | Bench, three runs each: 300 s with beta.6, 7 to 9 s with a build from the day before beta.7 | The old announcement was believed until it ran out |
| **Another device under the old name,** when it got the network address of one that was gone | Mended in beta.4 | Not counted before. Since then 31 of 31 tries on the bench stayed silent, as they should | Nobody checked whose sound it was |
| **The wrong one of two devices with the same name,** after a restart of the engine | Seen in beta.5 and beta.6. Mended in beta.7 | Now and then, not counted. It stayed wrong, with the alert "unit replaced" | The engine took the one it heard first |
| **All sound of a card gone for 2 to 5 s,** once, when a stream came back after half a day of silence | Stream 0.1.0-alpha.5 to beta.11. Not in Route | After more than 12.4 hours at 48 kHz | One calculation went through 2 billion samples |
| **Seconds of silence, and the counters said "no dropouts"** | Mended in beta.5 | Not counted: that was the fault. Now counted from half a second on | Silence was not counted while packets still arrived |
| Nothing at first: **a forged stream could be slipped into the list** | Mended in beta.4 | Only with `--dns-server` and `--dns-domain`, which are off unless given | Answers of the DNS server (the network's name service) were hardly checked. They are now, but that is no protection on a network you do not trust |
| **A double click in a send** on a busy computer | Mostly mended in beta.7 | Not counted, and nothing said so | A block of sound got a late time stamp. If two or three blocks in a row are late by the same time, it still clicks: mended in Stream 0.1.0-beta.16, not yet in Route |

Because of the half-day fault, Stream 0.1.0-beta.11 never went to crates.io, the Rust package site. Its programs are still on GitHub, with a warning to wait for beta.12.

## Two we caused with our own advice

- **`MemoryHigh=`.** From alpha.2 to beta.3 our documents advised this setting for boards with 256 MB or less. With it the engine can fall silent for good. [Take it out](Run-the-engine#memory-limits).
- **The firewall ufw.** Until beta.3 the lines we printed left out IGMP, the messages by which a switch knows who still wants a stream. On a switch that listens to them, a stream stopped after about 70 seconds. If you used those lines, [add the missing one](Troubleshooting#it-stops-after-about-a-minute-again-and-again). An update does not do it for you.

## One we could not explain

On 13 December, in our first hour with a real Dante AVIO adapter as the sender, 1,284 packets in a row were missing: a gap of about 1.3 s, 47 minutes in. Sender, switch or receiver: we do not know. The engine's history said nothing. A gap of 20 ms or more gets a line there now. ([The record](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.7/docs/hardware-test-results.md#one-hour-wired))

## One that is not in our hands

A laptop's display driver held up our sender for about 2 ms, twice a second, for minutes at a time. The Dante AVIO that played the stream was set to allow 2 ms. It dropped 1 or 2 ms of sound 286 times in 20 minutes. ([The record](https://github.com/Anyway-Audio/anyway-stream/blob/v0.1.0-beta.16/docs/hardware-testing.md#known-problems))

Later a Raspberry Pi 5 sent for three hours. On the two lines we recorded, 10.8 million packets each, none was lost or silent. We read that on the network, not at the adapter's output.

## Can they come back?

Of the 95:

- **56 are proven.** We took the mend out again, and a test failed. (One of them is held by the mend and the test in Control, our control library. Route's own mend is no longer needed.)
- **38 have a test that nobody has tried this way.** The test may not notice if the fault returns. Some run only on a Mac or on Windows.
- **1, in the Windows installer,** has a test that only reads the installer's source.

One fault was mended in two places and is counted twice.

## Known and not mended

- In rare cases [another device plays at a known one's address](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.7/CHANGELOG.md#010-beta7-2026-12-26): once in 3,000 simulated networks with many restarts.
- A device that takes over the address, the name and the stream address of another with no gap cannot be told from it, and plays ([same list](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.7/CHANGELOG.md#010-beta7-2026-12-26)).
- A redundant pair whose first path comes in another format is silent, though the second is right. It says "format mismatch" ([same list](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.7/CHANGELOG.md#010-beta7-2026-12-26)).
- A Linux computer in two networks can play a device of the wrong one, if both use the same stream address. Mended in [Stream 0.1.0-beta.16](https://github.com/Anyway-Audio/anyway-stream/blob/v0.1.0-beta.16/CHANGELOG.md#anyway-stream-010-beta16-2026-12-26). Route beta.7 is built on beta.15. We have not tried this case with Route.
- `anyway link`, Stream's connection between two sites, [can lose the sound one way for up to about 31 s](https://github.com/Anyway-Audio/anyway-stream/wiki/Links-between-sites#known-fault) on a long line.

These are the ones to know first. The CHANGELOG has more, under "Known limits". We are also working on faults that are not in it yet.

## Do I have it?

Type `anyway-route status` (from beta.5). It says which version runs, and whether a newer one is ready. On the routing page, open a device to see its version. Then look up what you hear in [Troubleshooting](Troubleshooting).
