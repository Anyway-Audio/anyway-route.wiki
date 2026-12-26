# FAQ

**What do I need to route audio?**
One computer with Anyway Route, a browser, and something that sends AES67.

**Does it replace Dante Controller?**
No. It cannot change a Dante device. You use Dante Controller to turn AES67 on, and to point a Dante receiver at a stream.

**How is it different from Dante?**
Dante, from Audinate, is a complete system: its own protocol, chips and modules that makers build in, and Dante Controller for routing. Many Dante devices can also speak AES67. Anyway Audio is open code on open standards only, and works with Dante devices through that AES67 mode.

**And from Dante Via?**
Dante Via, also from Audinate, puts the programs and audio devices of a Mac or Windows computer on a Dante network. Anyway Route with its [sound card](The-sound-card) does a similar job for an AES67 network, on Linux, a Raspberry Pi and a Mac.

**And from RAVENNA?**
RAVENNA, from ALC NetworX, is a technology that makers build into their devices. Those can exchange AES67 streams. Anyway Stream finds RAVENNA sessions. No RAVENNA device has been tried yet.

**Can a Dante device play what Anyway Route sends?**
Two AVIO adapters in AES67 mode did, for three hours, from a Raspberry Pi 5. No packet was lost on the network. Versions up to 0.1.0-beta.3 send the sound too late for a Dante device. No other Dante device has been tried.

**Must the page stay open?**
No. The computers do the work. Close it.

**Must one computer be the server?**
No. Every one stores its own routes and serves the page.

**What if a computer loses power?**
It is built to come back with its routes when it starts. Restarting an engine has been tested. Cutting the power has not. More: [When something fails](When-something-fails).

**How long is the delay?**
About 50 ms from an input to an output between two computers. Too long for hearing yourself. [Where it comes from](https://github.com/Anyway-Audio/anyway-stream/wiki/Where-the-delay-comes-from).

**Was it written by AI?**
Nearly all of it. [How it is made, and what checks it](How-it-is-made-and-tested).

**Can I use Wi-Fi?**
To open the page, yes. To listen, yes, with more delay. To send, no.

**Can I control it from my phone?**
Yes, in the phone's browser. An app is [in development](In-development).

**Who can change my routes?**
Anyone on your network. There is no login yet. The [secure control](https://github.com/Anyway-Audio/anyway-control/wiki/Secure-control) in Anyway Control 0.1.0-beta.8 is not in Anyway Route, so updating does not change this.

**Will it send my microphone?**
Only if you make a send for it.

**Which clock leads?**
The best one. See [Clocks and alarms](Clocks-and-alarms).

**Can I hear it over the internet?**
No. Anyway Route is for a local network. Between two sites joined by a VPN, the `anyway` command can carry audio: [Links between sites](https://github.com/Anyway-Audio/anyway-stream/wiki/Links-between-sites).

**Can another program patch it?**
Yes, over [AES70](Control-it-over-AES70) or [NMOS](NMOS).

**Is it certified?**
No. See [Standards and departures](Standards-and-departures).

**What does it cost?**
Nothing. It is free software under AGPL-3.0-or-later, with [commercial exceptions](https://github.com/Anyway-Audio/anyway-route/blob/main/COMMERCIAL.md) for makers who cannot ship AGPL code.
