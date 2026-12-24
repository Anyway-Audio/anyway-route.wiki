# Use the routing page

Every Anyway Route computer serves this page on port 8080. Any one shows the whole network. In this wiki an "engine" is one computer running Anyway Route.

![The matrix, clocks, alerts and events](images/routing-matrix.png)

(The pictures on this page show 0.1.0-beta.3. The squares mean the same today. Tabs, levels and the lock came with 0.1.0-beta.5.)

## The top of the page

- **The name of the computer that serves the page,** with one sign. A dot: every device answers. A cross: one does not. Press it for the list.
- **Locked or Unlocked.** Locked, a press only looks. Unlocked, a press routes. A phone starts Locked, a computer Unlocked.
- **Four tabs:** Matrix, Tree, Clocks, Alerts.

## The matrix

- **Rows send.** Each device, then each stream, then each channel.
- **Columns receive.** Each engine, then each output.
- **The device you are on comes first,** in the rows and in the columns.
- **Click a square** to route. Click again to remove. The page must say Unlocked.
- "The matrix moved as you pressed. Nothing changed; press again." means just that: a device came or went at that moment, and the page did not guess.
- **Focus** shows one device, and what it is connected to.
- An output plays **one** channel. A second click in a column moves the route. One channel may go to many outputs.
- Click a small triangle to fold a device. A dot shows that a route is inside.
- With the keyboard: Tab to a square, then Enter or Space.

### Below the matrix

"2 of 5 computers run an older version" means just that. **Show** lists each computer with its version. The page compares your computers with each other. It asks nothing on the internet.

### Levels

A mark beside each send shows its level, live: a dotted line for not measured, an empty box for silent, a bar for sound, red for too loud. The page shows levels of at most 16 engines at a time.

### The squares

| Square | Meaning |
|---|---|
| Solid black | Playing |
| Red with a hole | Playing, with dropouts |
| Red outline | Routed, but no sound arrives |
| Black outline | Turned off |
| Grey | The page cannot reach that engine |

Hold the pointer over a square for the reason.

| Words in the list | Meaning |
|---|---|
| `not seen` | A route exists, but its stream is not on the network now |
| `Dante only` | A Dante device with no AES67 stream yet. Click it for what to do |
| `no sends`, `no streams` | It is there, and sends nothing |
| `—` as a column | An engine with no outputs |

## Is it still the same device?

A route is made with one device. If that device is gone and another uses its address, the route is silent. When the engine is not sure, it asks. The question is in the alert, on the engine's page and where you follow the sound. Set the page to **Unlocked**, then press:

| Button | Press it when |
|---|---|
| **Accept this unit** | You put a new device in the place of the old one, and it plays |
| **Play it** | It is silent, and you want to hear what is sent there now |
| **It's the same device: play it** | You gave the device a new name. The new name stands beside the button |

The outputs stay as they were. If you press nothing, nothing changes. A device that you renamed always needs the press.

## Follow one sound

- **Tree:** every send, who receives it, and where it plays. **Problems only** leaves out what is well.
- **The path of one sound:** set the page to Locked and press a square, or press a channel's name. The first step that fails is red.

## Open an engine

Click its name.

![One engine: sends, receives, inputs, outputs, clock, history](images/engine-view.png)

| Section | What you can do |
|---|---|
| **Device** | Rename it. Say where it is, such as `FOH Booth / Rack B`: the matrix groups by that. See its version, address and uptime |
| **Sends** | Add one, name it, choose its channels and inputs, turn it on or off. **NEW** gives it a new network address |
| **Receives** | Label a receive, give it a second path, turn it on or off |
| **Inputs**, **Outputs** | Name each channel. With the [sound card](The-sound-card), set how many there are, 0 to 64 |
| **Clock** | Choose its role. See [Clocks and alarms](Clocks-and-alarms) |
| **History** | What happened, and who did it |

To remove a send for good, use an AES70 controller. The page can only turn one off.

## The other tabs

- **Clocks:** who leads, who follows. See [Clocks and alarms](Clocks-and-alarms).
- **Alerts:** what is wrong now. **Clear** hides an alert until it changes or comes back.
- **Events:** what happened. **Clear** hides them in this browser. The engine keeps its own log.
- **Pair a phone,** under the matrix: a code for the Anyway phone app, which is [not released yet](In-development). You do not need it: the page works in a phone's browser.

## What it stores, and where

Each engine keeps its own routes, on its own disk. The page stores nothing but what you folded, cleared and trusted. Close it, and the audio goes on.

## Limits

32 receives and 16 sends an engine. Up to 64 channels a receive and 8 a send. Sends are 48 kHz L24 with 1 ms packets.

## Engines the page does not find

It finds engines by multicast DNS. On a network without it, name the others in the address:

```
http://192.0.2.10:8080/?engine=ws://192.0.2.11:65001/
```

Not on the page yet: stored scenes, and the levels of the outputs of a sound device that the engine opens directly.
