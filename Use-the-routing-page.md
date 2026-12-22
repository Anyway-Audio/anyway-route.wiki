# Use the routing page

Every Anyway Route computer serves this page on port 8080. Any one shows the whole network. In this wiki an "engine" is one computer running Anyway Route.

![The matrix, clocks, alerts and events](images/routing-matrix.png)

## The matrix

- **Rows send.** Each device, then each stream, then each channel.
- **Columns receive.** Each engine, then each output.
- **Click a square** to route. Click again to remove.
- An output plays **one** channel. A second click in a column moves the route. One channel may go to many outputs.
- Click a small triangle to fold a device. A dot shows that a route is inside.
- With the keyboard: Tab to a square, then Enter or Space.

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

## Open an engine

Click its name.

![One engine: sends, receives, inputs, outputs, clock, history](images/engine-view.png)

| Section | What you can do |
|---|---|
| **Device** | Rename it. See its version, address and uptime |
| **Sends** | Add one, name it, choose its channels and inputs, turn it on or off. **NEW** gives it a new network address |
| **Receives** | Label a receive, give it a second path, turn it on or off |
| **Inputs**, **Outputs** | Name each channel. With the [sound card](The-sound-card), set how many there are, 0 to 64 |
| **Clock** | Choose its role. See [Clocks and alarms](Clocks-and-alarms) |
| **History** | What happened, and who did it |

To remove a send for good, use an AES70 controller. The page can only turn one off.

## Below the matrix

- **Clocks:** who leads, who follows. See [Clocks and alarms](Clocks-and-alarms).
- **Alerts:** what is wrong now. **Clear** hides an alert until it changes or comes back.
- **Events:** what happened. **Clear** hides them in this browser. The engine keeps its own log.
- **Pair a phone:** a code for the Anyway phone app, which is [not released yet](In-development). You do not need it: the page works in a phone's browser.

## What it stores, and where

Each engine keeps its own routes, on its own disk. The page stores nothing but what you folded, cleared and trusted. Close it, and the audio goes on.

## Limits

32 receives and 16 sends an engine. Up to 64 channels a receive and 8 a send. Sends are 48 kHz L24 with 1 ms packets.

## Engines the page does not find

It finds engines by multicast DNS. On a network without it, name the others in the address:

```
http://192.0.2.10:8080/?engine=ws://192.0.2.11:65001/
```

Not on the page yet: level meters, and stored scenes.
