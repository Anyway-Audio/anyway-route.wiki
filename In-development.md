# In development

**None of this is in a release.** Some of it is merged and waiting, some is being written. It may change or be dropped. There are no dates.

- **New screens for the routing page:** a tree of the whole system beside the matrix, a view that traces a route, and the location of each engine.
- **Level meters on the routing page,** planned for the next beta. Anyway Control's library [has them now](https://github.com/Anyway-Audio/anyway-control/wiki/Level-meters), for people who build a device.
- **An iPhone app.** The page's "Pair a phone" code is for it.
- **A list of trusted clocks, kept in the engine,** and a way to accept a held clock step without a restart.
- **ufw and nftables** in the engine's firewall check, and the missing IGMP line in what the installer prints.
- **Secure control.** Pair a controller once. Then only approved people can change a route. Anyway Control's library [has it now](https://github.com/Anyway-Audio/anyway-control/wiki/Secure-control). Anyway Route does not yet.
- **More NMOS:** channel mapping (IS-08), system settings (IS-09), control and health (IS-12, BCP-008). Anyway Control's library [has them now](https://github.com/Anyway-Audio/anyway-control/wiki/NMOS-in-your-program#show-how-a-device-is-doing). Anyway Route does not serve them yet. A registry to try is [in Anyway Control](https://github.com/Anyway-Audio/anyway-control/wiki/NMOS-in-your-program#try-the-registry).
- **A compliance switch** for each standard. The `anyway` command [has it now](https://github.com/Anyway-Audio/anyway-stream/wiki/Keep-to-the-standard). Anyway Route does not yet.
- **Following a replaced unit:** find a stream again by who sends it, not by its name.
- **Links between sites** in Anyway Route. The `anyway` command [has them now](https://github.com/Anyway-Audio/anyway-stream/wiki/Links-between-sites), over a VPN.

## Planned, not started

- **Scenes:** store and recall a set of routes across engines, and see what will change first.
- **Identify a device** from the routing page.
- **Small devices:** a memory budget test, and a bigger computer that serves the page for them.
- **NMOS:** what a receiver takes (BCP-004).
- **A written definition of the engine, with a test,** so that anyone's hardware can behave the same.
- **Windows,** supported and run on a real network.

What is out now: [CHANGELOG](https://github.com/Anyway-Audio/anyway-route/blob/main/CHANGELOG.md). The short plan for every product: [roadmap](https://anyway.audio/roadmap/).
