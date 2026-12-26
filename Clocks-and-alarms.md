# Clocks and alarms

All audio devices on a network share one clock. New to that? Read [PTP clocks, simply](https://github.com/Anyway-Audio/anyway-stream/wiki/PTP-basics-and-domains) first.

**Most people need to do nothing.** The best clock leads by itself.

## The Clocks list

| State | Meaning |
|---|---|
| **Leader** | The clock the others follow. There should be one |
| **Follower** | Good |
| **Locking** | Getting there. Wait some seconds |
| **Idle** | This engine needs no clock now: it neither receives nor sends |
| **Free-run** | On its own time, following nobody |
| **Rival** | A second leader. A fault: see below |

**Rank** 1/3 means the best of three. **Offset** is how far a clock is from the leader.

## Roles

| Role | When to use it |
|---|---|
| **Auto** | Almost always. A Dante device or a grandmaster leads ahead of it |
| **Pinned primary** | You want this computer to lead, ahead of everything left automatic |
| **Pinned backup** | It leads when the primary is gone |

**The leader is gone?** Another engine takes over, and the streams between the others play on. This is so from 0.1.0-beta.6. Before, on a network with engines only, they could fall silent for minutes. [Measured](When-something-fails).

A pinned clock first follows the clock that leads now, and takes over once locked. So the time does not jump. Do not pin a computer if you own a real grandmaster.

An engine leads only on a cable. `--no-serve` keeps it from ever leading. An engine that only receives does not lead unless it is pinned.

## Two leaders

The page marks one **Rival**, with a red line. Almost always a firewall is the cause: a computer that cannot hear the clock believes it is alone, and leads.

1. On the computer marked Rival, open UDP 319 and 320: [Firewalls and switches](https://github.com/Anyway-Audio/anyway-stream/wiki/Firewalls-and-switches).
2. Check that both are on one VLAN and in one domain.
3. Restart that engine.

## Alarms, and what to do

**Fail** means something is not working. **Warn** means look when you can.

### The clock

| Alert | Level | What to do |
|---|---|---|
| Clock unlocked | Fail | Is the leader on? Is the firewall open? Is the domain the same? |
| Unknown leader | Fail | A clock the page does not know leads. If it is yours, click **Trust leaders**. If not, find it and unplug it |
| Leader by priority | Fail | Someone set a clock to win by its number, not its quality. Correct it if nobody meant to |
| Leader thrashing | Fail | The leader changed 3 times in 10 minutes. Look for a loose cable, or two clocks that cannot hear each other |
| Master contested | Fail | Two devices claim to be one clock. Look for a cloned machine |
| Step held | Fail | Only with `--ptp-max-step`. The leader's time jumped and the engine did not follow. Check the leader. To accept the new time, restart the engine, or call `AcceptHeldStep` [over AES70](Control-it-over-AES70) |
| Leader changed | Warn | Normal after a restart. Clears after a minute |
| Leader stepped | Warn | The leader's time jumped. Once is normal after it restarts |
| Path delay jumped | Warn | The network path changed. Look for a loop, or a link that changed speed |
| PTP excess traffic | Warn | More PTP than there should be. Look for a second clock, or a tool that floods the network |
| Clock role set from another host | Warn | Someone changed a role from another computer. Was it you? |
| Leader refused | Warn | Only with a list of trusted clocks in the engine (below). A clock that is not on it wants to lead, and is not followed. If it is yours, add it |
| Sync lost | Warn | Audio plays on by the last known time. See "Clock unlocked" if it stays |

### The audio

| Alert | Level | What to do |
|---|---|---|
| Silence | Fail | No packets. Is the sender on and wired? [Troubleshooting](Troubleshooting) |
| Margin low | Warn | Packets arrive only just in time. Check the switch and Wi-Fi |
| Resyncing | Warn | The sound device and the stream disagree on time. Try another device |
| Address taken | Fail | The route's device is gone, and another uses its address. The route is silent. [What to press](Use-the-routing-page#is-it-still-the-same-device) |
| Unit replaced | Warn | It plays, but perhaps from another device than before. [What to press](Use-the-routing-page#is-it-still-the-same-device) |
| Address shared | Warn | Two devices send to one address. Your route plays on. Give one of them a new address |

### The engine

| Alert | Level | What to do |
|---|---|---|
| Patch unreadable | Fail | It runs with no routes. Restore a copy: [The patch file](Write-a-patch-file#if-the-file-is-damaged) |
| Patch recovered | Warn | It used the copy before the last change. Check your last change |
| Patch edited | Warn | Someone edited the file by hand. Fine, if it was you |
| Changes not kept | Warn | Started with `--read-only`. Changes go at a restart |
| Pinned | Info | Started with `--pinned`. Changes are refused on purpose |
| Same device ID | Warn | Two computers were made from one disk image. [What to do](Troubleshooting#two-computers-show-as-one) |
| Patch over profile | Fail | More streams, sends or audio than the engine may hold. The alert names what waits. Switch something off, or leave out [`--profile small`](Run-the-engine#small-devices) |
| Sound given up | Fail | Only with `--watchdog-sound`. The sound card stood still again after 3 new starts. Look at the card |
| NMOS registry refuses | Warn | Control systems there do not see this engine, or parts of it. The registry's own log says why |
| Another NMOS system, or its PTP domain | Warn | The plant's settings are of another system than last time, or name another clock domain. Nothing was changed. Was the engine moved? |
| Slow NMOS heartbeat | Warn | The plant asks for it more than 60 seconds apart. A registry may drop the engine in between |
| Streams seen full, devices found full | Warn | More than 1024 on the network. The rest are not listed |
| Keys not announced | Warn | Others may not find this engine. Restart it, and report it |

**Trust leaders** is kept by your browser only. It stops the alarm. It does not stop an engine from following a clock.

**A list of trusted clocks in the engine** does stop it. It is new in 0.1.0-beta.5, off by default, and set over AES70, not on the page: [docs/aes70.md](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.5/docs/aes70.md#the-ptp-guards).

### "Unknown leader" after an update of Anyway Stream

A computer that runs the `anyway` command has a new clock identity from Anyway Stream 0.1.0-beta.9. If it leads your network, the page does not know it any more.

1. Find the new identity: `anyway ptp query default --interface 192.0.2.10`, from any computer with that command.
2. Compare it with the leader on this page.
3. If they are the same, click **Trust leaders**. Do this in each browser you use.

**Forget trusted** empties the list, old identities too. Then trust the leader you have now. **The engines themselves have a new clock identity from 0.1.0-beta.5.** The page knows them, so it raises no alarm. But a list in a switch or in another program holds the old ones: write it anew. Every place such a list can be: [New clock identities](https://github.com/Anyway-Audio/anyway-stream/wiki/PTP-basics-and-domains#new-clock-identities-from-010-beta9).

The exact rules and times: [docs/aes70.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/aes70.md#health-and-alerts). Alerts in your own monitoring: [Monitoring](Monitoring).
