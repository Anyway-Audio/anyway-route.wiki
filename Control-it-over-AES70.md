# Control it over AES70

The routing page is one AES70 controller. Any other may do the same: read the engine, change its routes and sends, and follow every change live. New to AES70? See [Anyway Control](https://github.com/Anyway-Audio/anyway-control/wiki).

## Connect

| Way | Where |
|---|---|
| TCP (OCP.1) | Port **65000** |
| WebSocket | Port **65001**, path `/` |

The engine announces both by multicast DNS (`_oca._tcp`, `_ocaws._tcp`) under its name. It answers this computer and its own subnet only. **There is no login:** whoever connects can change everything.

## From a terminal

With [`anyway-control`](https://github.com/Anyway-Audio/anyway-control/wiki/Use-the-anyway-control-command):

```
anyway-control browse
anyway-control tree 192.0.2.10:65000
anyway-control set 192.0.2.10:65000 1 DeviceName "Hall"
```

To add and remove routes, use the script in the repository. It needs Python 3.12 and [AES70py](https://pypi.org/project/aes70py/):

```
scripts/bench.py 192.0.2.10 list
scripts/bench.py 192.0.2.10 add "Stage box" 1:1 2:2     # stream channel : output
scripts/bench.py 192.0.2.10 counters
scripts/bench.py 192.0.2.10 history 20
```

## The objects

Find them by role, not by number.

| Role | Class | What it holds |
|---|---|---|
| `Streams` | OcaMediaTransportApplication (standard) | Receives, sends, inputs, outputs, counts |
| `Anyway Device` | Our own | Finer states, the clock and its role, history |
| `Anyway Engine` | Our own | Streams and devices seen, alerts, health, events |
| `Control Network` | OcaControlNetwork (standard, older) | There for older controllers |

And the device manager (object 1): name, version, and the location (`DeviceRole`).

## Everyday jobs with the standard class

| Job | Method on `Streams` |
|---|---|
| Add a receive or a send | `AddEndpoint` |
| Remove one | `DeleteEndpoint` |
| Turn on or off | `ApplyEndpointCommand` |
| Change which channel plays where | `SetEndpointChannelMap` |
| Label a receive, rename a send | `SetEndpointUserLabel` |
| Read the packet counts | The endpoint's counter set |

A change is saved before it is answered. A refused change alters nothing.

| Endpoint state | Meaning |
|---|---|
| NotReady | Turned off, or no outputs |
| Ready | Looking for the stream |
| Connected | Found, not playing yet |
| Running | Playing |
| ErrorHalt | 1: two sources use its name. 2: a format it cannot play |

## Tried with

AES70py, `anyway-control`, and Anyway's own page. **No other maker's controller has been tried.** If yours cannot see something, that report is welcome.

Every method and number: [docs/aes70.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/aes70.md). Our own classes may change before 1.0.
