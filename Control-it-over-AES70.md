# Control it over AES70

Anyway Route is patched over AES70 (OCA). A controller connects to the engine, sees its outputs and inputs, adds, changes and removes the streams it receives, and makes, changes and removes the streams it sends. Every change is saved in the patch file before the controller is answered.

## Connecting

The engine serves OCP.1 over TCP on port **65000**, unless started with `--port`. It listens on the interface address you gave. **It does not announce itself on the network yet**, so `anyway-control browse`-style discovery will not find it. Give the controller the engine's address and port.

**There is no login.** Anyone who can reach that port can see and change the patch. Keep the engine on a network you trust. Authenticated control is planned for later.

## Which controllers have been tried

Every patch so far was made with the repository's `scripts/bench.py`, which uses AES70py, plus one hand-written OCP.1 command. **No other AES70 controller has patched the engine.** If yours cannot see its endpoints, or a command is refused, that is a useful report. It has not been written down that Anyway Control's `anyway-control` tool works against it either.

## With the bench script

You need Python 3.12 or newer, AES70py, and the `promise` package. Point `AES70PY` at an AES70py source tree if it is not importable.

```
scripts/bench.py 192.0.2.10 list
scripts/bench.py 192.0.2.10 add "Stage box" 1:1 2:2     # stream channel : output
scripts/bench.py 192.0.2.10 states
scripts/bench.py 192.0.2.10 counters    # received, lost, dropouts
scripts/bench.py 192.0.2.10 history 20
```

`map`, `enable`, `disable` and `delete` take a subscription's number. Use `--port N` if the engine uses another port.

## The objects

| Object | Role | Class | What it holds |
|---|---|---|---|
| 1 | DeviceManager | OcaDeviceManager | The engine's name, model, manufacturer, version, operational state |
| 4 | SubscriptionManager | OcaSubscriptionManager | Subscriptions to change notifications |
| 100 | (empty) | OcaBlock | The two objects below |
| 4096 | Streams | OcaMediaTransportApplication | The subscriptions as input endpoints, the sends as output endpoints, the outputs and inputs as ports |
| 4097 | Anyway Route | AnywayRouteSubscriptions (an extension) | Fine states, device states, receive counts, the history |

**Find objects by role in the root block**, not by number. The root block's own role is empty.

## What the standard class does

- A **subscription** is an input endpoint. A **send** is an output endpoint.
- The sound device's outputs are output ports. The input device's inputs are input ports.
- The channel map of an endpoint says which stream channel goes to which output. One stream channel may feed several outputs. An output takes one channel, and belongs to one subscription at a time.
- `AddEndpoint` adds a subscription (or, with direction Output, a send). `DeleteEndpoint` removes it. `ApplyEndpointCommand` enables or disables it. `SetEndpointChannelMap` replaces the map. `SetEndpointUserLabel` changes the label (for a send, that renames it).
- Limits: 32 subscriptions, 16 sends, up to 64 channels per subscription, up to 8 per send.
- A refused change leaves the patch as it was. Answers are ParameterOutOfRange, ParameterError, BufferOverflow (too many endpoints) or DeviceError (the patch file could not be saved).
- `SetDeviceName` saves the engine's name to the patch.

## The state a controller sees

| What the engine sees | Endpoint state |
|---|---|
| Disabled | NotReady |
| Looking for the stream | Ready |
| Found, not playing yet | Connected |
| Playing | Running |
| Two sources carry its name, or a format it cannot play | ErrorHalt (error code says which) |

The extension object has finer states: disabled, missing, found, receiving, conflict, format mismatch, no output device, no outputs.

## The Anyway Route extension

`AnywayRouteSubscriptions` carries what the standard class has no place for: `GetStates`, `GetHistory`, `GetSendStates`, `GetDeviceStates`, `RepickSendGroup`, `GetCounters`, and events for changes. Its class ID is Anyway Route's own choice and is listed as **provisional** at the end of [docs/aes70.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/aes70.md). It may change.

## Notes on sends

- A send's address is picked by the engine, and does not change by itself. If another origin announces a stream at that address, the send stops and reads conflict. Use `RepickSendGroup` to give it a new one.
- A send is refused on a link that is not wired unless the engine was started with `--send-on-wifi`.

Draws on: [docs/aes70.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/aes70.md), [README.md](https://github.com/Anyway-Audio/anyway-route/blob/main/README.md), [docs/hardware-test-results.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/hardware-test-results.md).
