# Glossary

The words of Anyway Route. Words of network audio in general, such as AES67, multicast and PTP, are in the [shared glossary](https://github.com/Anyway-Audio/anyway-stream/wiki/Concepts).

**Alert.** Something wrong now. It clears by itself when it is right again.

**Anyway Card.** The virtual sound card on a Mac.

**Channel map.** Which stream channel plays on which output.

**Conflict.** Two devices use one stream name, or one address.

**Dropout.** A gap of 20 ms or more in what you hear.

**Endpoint.** AES70's word for a receive or a send.

**Engine.** One computer running Anyway Route.

**Event.** Something that happened. It stays in the log.

**Found, missing.** Found: the stream is on the network. Missing: it is not, and the engine keeps looking.

**History.** The engine's log, on the page and in `patch.log`.

**Leader, follower, rival.** See [Clocks and alarms](Clocks-and-alarms).

**Location.** Where an engine is, such as "FOH Booth / Rack B". Set over AES70. The page does not show it yet.

**Margin, headroom.** How much later packets could come before you would hear a gap.

**Null card.** A sound card that nothing hears, for a computer with no sound.

**Output, input.** One channel out of, or into, the engine's sound device.

**Patch, patch file.** All of an engine's routes and sends, and the file that holds them.

**Pinned.** Of a clock: forced to lead. Of an engine: started with `--pinned`, so nobody can change it.

**Receive, subscription.** A standing order: "play that stream here". It is stored.

**Route.** One channel of a stream to one output. A square in the matrix.

**Second path.** The same stream over a second network.

**Send.** A stream the engine makes from its inputs.
