# Concepts

A plain-language glossary for someone new to audio over IP and patching.

**Patch.** The list of which stream goes where. "Stream A, channel 1, plays on output 3" is one line of a patch.

**Subscription.** A receiver's standing instruction: "listen to the stream with this name, and play channel 1 on output 3." In Anyway Route it is stored, so it survives a restart.

**Send.** A stream the engine makes from its sound input device and puts on the network.

**Endpoint.** In AES70 terms, one end of a stream. A subscription is an input endpoint. A send is an output endpoint.

**Port.** In AES70 terms, one channel of the sound device. Outputs and inputs are ports.

**Channel map.** Which stream channel goes to which output (or which input goes to which stream channel).

**Engine.** The program that runs in each endpoint. It holds the subscriptions, stores them, and brings streams back by itself.

**Controller.** A program that connects to the engine and changes the patch. Any AES70 controller can. Anyway Route's own app does not exist yet.

**AES67.** The standard that carries the audio over the network. Dante devices can run in "AES67 mode". See the [Anyway Stream wiki](https://github.com/Anyway-Audio/anyway-stream/wiki).

**AES70 / OCA.** The standard that controls devices. Anyway Route uses its stream-connection classes wherever they fit. See the [Anyway Control wiki](https://github.com/Anyway-Audio/anyway-control/wiki).

**OcaMediaTransportApplication.** The AES70 class that holds media stream endpoints. In Anyway Route it is the object with the role "Streams".

**Extension class.** An AES70 class that a maker adds for things the standard has no place for. Anyway Route has one, `AnywayRouteSubscriptions`, for fine states, counts and history. It is provisional.

**SAP and SDP.** How streams announce themselves: an SDP text describes the stream, and SAP carries it on the network. The engine looks streams up by their session name.

**Session name.** The name in a stream's SDP (its `s=` line). Anyway Route matches a subscription to a stream by this name, exactly.

**Multicast group.** An address that many receivers can listen to. Anyway Route picks sends' groups in 239.69.0.1 to 239.69.255.254.

**PTP, grandmaster, domain.** The network's shared clock, the device that keeps it, and its numbered group. With a send, the engine may serve a PTP clock of last resort if it is alone on a wired link.

**Missing, found, receiving.** The engine's fine states of a subscription: looking for the stream, found but not yet playing, and playing.

**Conflict.** Two sources carry the same stream name, or another origin announces a stream at a send's address.

**Dropout.** A gap of 20 ms or more in which audio was not played. Anyway Route writes one history line for each. (This threshold is provisional.)

**History.** The engine's log of events, one line each, printed as it runs and written to a `.log` file beside the patch.

**Patch file.** `patch.toml`. See [Write a patch file](Write-a-patch-file).

Draws on: [README.md](https://github.com/Anyway-Audio/anyway-route/blob/main/README.md), [docs/aes70.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/aes70.md), [docs/patch-file.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/patch-file.md). The definitions are plain wording, not quotations from any standard.
