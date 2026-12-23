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

- **You also hear it on the speakers.** The first two outputs play on your normal sound output too. To stop that, add `--no-speakers`.
- **To hear it on another output,** make that one the default output. The sound follows.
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
- **To hear a route on the speakers:** the card does not play there. Install with Homebrew or the install line instead, which play on the Mac's own output.

## How many channels?

Open the engine on the [routing page](Use-the-routing-page#open-an-engine) and set the count of inputs and outputs, 0 to 64 each. Changing a count disconnects programs for a moment.

A new engine with the card makes one send of inputs 1 and 2, named after the computer. Without the card it makes none, so a microphone is never sent by surprise.

## Windows

There is no card yet.

The detail: [docs/virtual-card.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/virtual-card.md).
