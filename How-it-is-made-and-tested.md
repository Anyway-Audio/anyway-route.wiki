# How it is made, and what checks it

Nearly all of the code is written by an AI, under one person's direction. The reviews before a release are made by other sessions of the same AI, so they can share a blind spot. No engineer from outside has reviewed it. This page says what we do about that, and what is still missing. Counts and states are of 26 December 2026.

## Who makes it

One person decides what is built, what is released and what is claimed. Claude, an AI made by Anthropic, writes nearly all of the code and the tests, and most of these texts.

The project's history names Claude in each change it worked on. To count them, in a copy of the repository:

```
git log --no-merges --oneline v0.1.0-beta.7 | wc -l
git log --no-merges --oneline -i --grep='^Co-Authored-By:.*Claude' v0.1.0-beta.7 | wc -l
```

| | Changes (commits) | Naming Claude | First one |
|---|---|---|---|
| Anyway Route, up to 0.1.0-beta.7 | 373 | 373 | 12 December 2026 |
| Anyway Stream, up to 0.1.0-beta.16 | 1,189 | 1,185 | 11 December 2026 |

All of it is about two weeks old. No amount of testing replaces years in other people's racks.

An AI writes code and tests quickly. It can also be wrong with great confidence, and a second AI may agree with it. So a claim needs a test or a measurement behind it, and these wikis try to say which.

## What is checked

The tests in the first row and the rehearsal in the last belong to every release now. The rest was run on the versions or dates given.

| What | How | What it does not show |
|---|---|---|
| **Every change** | Automatic tests on Linux, macOS and Windows. Linux and macOS must pass | Windows may fail without stopping a release of Route, and 45 tests are left out there. GitHub asks for no approving review: the tests and the owner's approval are the gate |
| **Damaged and hostile input** | Fuzzing: a program feeds the code random, damaged data and waits for a crash. In the night of 21 December, 13 of Stream's readers and the one for Route's patch file ran 8 hours each: 7.6 billion inputs, no crash. On 24 December 54 such tests of all our code ran for about two hours each. Four stopped at a fault, three in Anyway Control and one in Anyway Base. All four are mended in what Route 0.1.0-beta.7 is built on | Code written since then has had less. It does not listen to the sound |
| **Every route, by its sound** | Five engines on one computer, a different tone on every input, and a program that listens to every output. 1,600 of 1,600 routes were right, with 0.1.0-beta.5 and with beta.6 | Virtual cables and sound cards, not real ones. The released beta.7 has not been through it yet |
| **When something goes** | The same five engines, while one is killed or frozen, a cable is out, packets are lost or late, or the patch file is damaged | A real power cut. See [When something fails](When-something-fails) |
| **Standards** | For NMOS, the open standards for control in broadcast: the testing tool of AMWA, which publishes them, on builds of 22 and 23 December | It is not a certificate. 26 tests of IS-12 (status and control) fail, because Route refuses labels set by a controller, and 4 of IS-05-02 (connecting). See [NMOS](NMOS) |
| **Real devices** | Dante AVIO adapters, a Mac, a Linux laptop, Raspberry Pis and a Windows computer | Any other maker's audio device, or a large network. Every result is our own. See [Compatibility](Compatibility) |
| **The download** | A rehearsal builds and installs the packages first. The owner then approves the signing by hand. Each file gets a signed note of which workflow built it: [check yours](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.7/docs/verifying-downloads.md) | That the code is right. It shows only where the file came from |

**Is the listener itself any good?** We planted wrong tones to find out. It found 92 of 100 that lasted 1 ms, and all of those that lasted 5 or 20 ms. So it can miss a wrong source of about 1 ms or less.

## Do the tests notice anything?

A test that never fails proves little. So we break our own code on purpose.

- **Undoing our mends.** We listed 95 serious faults mended from 11 to 25 December, in all our code. For 56, the mend was taken out again in a copy, and a test failed as it should. (For one of them that holds in Control, not in Route.) 38 have a test that nobody has tried this way, and one has a test that only reads the installer's source. Two had no test until then. See [Faults we found](Faults-we-found).
- **Small deliberate errors.** In the part that decides who plays, a program made about 1,100 small changes, one at a time. The tests missed 280 of them. Some may be harmless. It is still too many, and work on it goes on.
- **Random tests.** Until 25 December, 26 of them repeated the same cases on every run. Given new ones, they found a fault within half an hour, in Anyway Control's NMOS controller. It was mended the same day, but the mend is not yet in a release of Control. From that night on they get new cases each night.

## Comparing with other receivers

There are no results here yet. A fair test gives each receiver the same sender and the same fault, and records what comes out. The program that counts the breaks also writes the list of where we lose, so that nobody picks the lines by hand.

## What we have not got

- A review by an engineer from outside
- A test report from anybody else
- A certificate
- A long run of 0.1.0-beta.7, which came out on 26 December
- A power cut on real hardware

## If you do not trust it

Keep what you have, and run this beside it, on a network with no show on it. Start it with `--no-serve`, so that it never leads the clock. Without another clock on that network, its sends then wait.

If it does something wrong, [tell us](https://github.com/Anyway-Audio/anyway-route/issues).
