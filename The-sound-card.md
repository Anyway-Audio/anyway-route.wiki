# The sound card

Anyway Route can add a sound card to the computer. What programs play to it goes to the network. What the network sends to this computer, programs can record from it.

Three choices, set with `--card`:

| Choice | The engine uses |
|---|---|
| `virtual` | The Anyway sound card |
| `device` | The computer's own sound device |
| `null` | No sound. It still routes and serves the page |

## Linux

You have the card if you installed `anyway-route-desktop`, or used the install line on a PipeWire desktop. In the sound settings, for a computer named "studio":

| Name | Use it to |
|---|---|
| **Output: Anyway Route (studio): to network** | Send. Choose it in a program, or in the sound settings |
| **Input: Anyway Route (studio): from network** | Record what is routed to this computer |

- **App 1 and 2 are not heard on the speakers by themselves any more.** Route them to Speakers in the grid. At the update, a route on Speakers 1 and 2 is made once for each route on App 1 and 2, so you hear what you heard.
- **`--no-speakers`** leaves out all of the computer's own sound outputs, on every system. Start this version once with it before you take it out of an older setup.
- **Do not move Route's stream** to another output in the sound settings. It is taken back. Route to the other output in its own columns.
- It never becomes your default device by itself.
- It needs PipeWire 0.3.49 or later. Playing on the speakers too needs 0.3.64.

Change the choice with the install line. It is kept through updates:

```
curl -fsSL https://raw.githubusercontent.com/Anyway-Audio/anyway-route/main/scripts/install.sh | sh -s -- --card device
```

With a package, put it in the settings file: [Give the service options](Run-the-engine#give-the-service-options).

## Mac

The installer package adds a device named **Anyway Card** and uses it.

- **To send:** choose *Anyway Card* as the output, in the system or in a program.
- **To record:** choose *Anyway Card* as the input.
- **To hear a route on the speakers:** route it to Speakers in the grid. This is new in 0.1.0-beta.7. The Mac's whole test suite passed; no sound was heard on a real Mac.

## Sound outputs

![A pulled output, Example USB, is red](images/outputs-gone.png)

Every sound output of the computer is a column group in the grid: **Speakers** (the output the computer uses), and the others behind one narrow column.

- Speakers follow the output you pick in your sound settings. When theirs is pulled out, they stay with it and go red, whatever the system uses next, also if the engine starts again. Press "Use" with an output's name at the alert to send them on.
- A pulled output is silent and red, and the alert says "silent: Example USB is not here". Nothing plays on another in its place. It plays again when it is back.
- If it comes back with fewer channels, the alert says so and what is routed to the others is red.
- On Linux, another profile of the same card (analog or HDMI) picked in the sound settings is followed. An HDMI cable pulled out of it is not, and nor are headphones. Not tried with a real cable.
- Not heard on a real Mac or Windows computer, and no card with several outputs was tried.

![The same output plugged in](images/outputs-open.png)

![The alert "silent: Speakers: Laptop is not here", with USE TELEVISION](images/outputs-alert.png)

## How many channels?

Open the engine on the [routing page](Use-the-routing-page#open-an-engine) and set the count of inputs and outputs, 0 to 64 each. Changing a count disconnects programs for a moment.

A new engine with the card makes one send of inputs 1 and 2, named after the computer. Without the card it makes none, so a microphone is never sent by surprise.

## Windows

There is no card yet.

The detail: [docs/virtual-card.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/virtual-card.md).
