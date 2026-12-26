# Troubleshooting

Find your symptom.

| Symptom | Go to |
|---|---|
| The page does not open | [The page](#the-page-does-not-open) |
| My Dante device's stream is missing | [Missing streams](#a-stream-is-not-listed) |
| Another Anyway computer is missing | [Missing computers](#another-computer-is-not-listed) |
| Routed, but I hear nothing | [Silence](#routed-but-silent) |
| It plays for about a minute, stops, and comes back | [IGMP](#it-stops-after-about-a-minute-again-and-again) |
| Clicks, gaps, red squares | [Dropouts](#dropouts) |
| Everything I send falls silent for a second (Linux) | [All sends fall silent](#all-sends-fall-silent-for-a-second-linux) |
| My send does not go out | [Sends](#a-send-does-not-go-out) |
| Two leaders, or a clock alert | [Clocks and alarms](Clocks-and-alarms) |
| My routes are gone | [Routes gone](#my-routes-are-gone) |
| It will not start | [It will not start](#it-will-not-start) |

## The page does not open

1. **Use the address with numbers.** Many phones, ChromeOS, and browsers with "secure DNS" cannot open `.local` names. Nor can a browser installed as a Flatpak.
2. **Find the address:**
   - Linux, Raspberry Pi: `journalctl --user -u anyway-route -o cat | grep 'web:'`
   - Mac: `grep 'web:' ~/Library/Logs/anyway-route/output.log`
   - Or look for the computer in your router's list, and add `:8080`.
3. **Same network?** Guest Wi-Fi and mobile data cannot reach it.
4. **Is it running?** `systemctl --user status anyway-route`
5. **Firewall:** open TCP 8080 and 65000 to 65001. See [Firewalls and switches](https://github.com/Anyway-Audio/anyway-stream/wiki/Firewalls-and-switches).
6. **Another program on port 8080?** The log says so. Choose another port with `--web 8081`.

## A stream is not listed

- **"Dante only"** beside the device: it is seen, but sends no AES67. Do the [Dante steps](https://github.com/Anyway-Audio/anyway-stream/wiki/Dante-and-other-AES67-devices#dante-devices).
- Wait a minute. Devices announce every 30 seconds or so.
- The device must be on the same VLAN as the engine.
- Open UDP 9875 and 5353, and IGMP.

## Another computer is not listed

- Both must have UDP 5353 open.
- Wired and Wi-Fi on together? The engine uses one, the wired one. The log's `interface:` line says which.
- No multicast on that network? Name it in the page's address: [Use the routing page](Use-the-routing-page#engines-the-page-does-not-find).

## Routed, but silent

1. Hold the pointer over the square. It says why.
2. **Mac with the package:** route the stream to Speakers in the grid to hear it there. See [The sound card](The-sound-card#mac).
3. **Raspberry Pi OS Lite, installed with the install line:** it has no sound card unless you add `--card device`. See [Raspberry Pi](Install-on-a-Raspberry-Pi#3-install).
4. Check the volume, and that the right output is used. `anyway-route devices` lists them, `--device` picks one.
5. Is the sender sending silence? Play something you know into it.
6. A clock alert? See [Clocks and alarms](Clocks-and-alarms).

7. **Did the sending computer get a new address** while it ran? Up to 0.1.0-beta.6 its listeners were silent for about 5 minutes or longer, and the alert said "no packets". Fixed in 0.1.0-beta.7: they follow within seconds, if DNS-SD finds the device ID they know it by at the new address.
8. **A cable pulled for a moment?** Sound is back 0.5 to 1.3 s after the link is back (virtual cables and a switch that forgets, no real cable; beta.7). Beta.6 took up to 16 s. Mac and Windows: a pull under a second can be missed.
9. **An output is red?** See "An output is red", below.

## An output is red

That sound output is pulled out, or failed. Nothing plays on another one in its place, on purpose. Plug it in again and it plays by itself. Or press "Use" at the alert with the name of another output, to send what was routed there on. If the card came back with fewer channels, only the channels it no longer has are red. Hold the pointer over the square: it says why.

## TAKE is grey

The red line next to it says why. The words the page uses:
- "Not connected: TAKE waits": the page's own link to the engine is lost. Your edits stay, and a reload keeps them.
- "Front fill amp is not reachable": a device or send you planned for does not answer. After 10 seconds the edit leaves the count. "... is being read": a device is not read yet after a reload.
- "The last TAKE waits for Front fill amp": the take before has not been answered yet.
- "The list has just changed": a short rest after the list changed. It clears by itself.

Press CANCEL to drop the plan and start again.

"No answer: maybe made. Look before you press again." means the link went just as a change was on its way. Look at the grid before you press again.

## A spare plays

A device went away for 5 seconds or more, and exactly one other of the same name is now at that address. It plays in its place, marked "(spare)", and an alert says so at once. Nothing moves back by itself when the first one returns. Press "Use the first one" at the alert to give it its routes, or "Accept this unit" to keep the spare. If the other device states a different device ID, it is not played until you press "Play it". That stays so after a restart of the engine. Two devices with a send of one name: the one you picked plays, also after a restart. The other is its backup and takes over, flagged, when the picked one goes or is not heard within 2 s. For 5 minutes from the engine's start it goes back to the picked one when it comes; press "Accept this unit" to keep the other.

## Garbled after a send got more or fewer channels

This was a fault **up to 0.1.0-beta.5**. Update the computers that play it. Two cases are left: the send changed in the first 30 seconds after the listening engine started, or the device lists its streams only the RAVENNA way.

## The others fall silent when one computer is switched off

This was a fault **up to 0.1.0-beta.5**, on a network where only engines keep the time. Update them all.

## An alert says "address taken" or "unit replaced"

The device of this route is gone, or another one may have its place. "Address taken" is silent, "unit replaced" plays. From 0.1.0-beta.7 "unit replaced" comes with the spare's first sound. One press settles it: [Is it still the same device?](Use-the-routing-page#is-it-still-the-same-device)

## Two computers show as one

They were made from one disk image, so both have the same device ID. An alert, "same device ID", names the other. On one of them:

1. Stop the engine.
2. Delete the file `device-id`, beside [the patch file](Run-the-engine#where-things-are).
3. Start the engine.

## Two engines are out of step

Do both run the same version? An engine of 0.1.0-beta.3 or older is 25 ms out of step with a newer one. Update them together.

## It stops after about a minute, again and again

The log says `stopped receiving after 72 s` and later `missing for 30 s: joining again`. The switch asks who still wants the stream (IGMP), and your firewall drops the question.

- **Fedora, RHEL:** `sudo firewall-cmd --add-protocol=igmp && sudo firewall-cmd --permanent --add-protocol=igmp`
- **Ubuntu, Debian with ufw:** `sudo ufw allow in proto igmp from any to 224.0.0.0/4`

From 0.1.0-beta.5 the engine warns about ufw at its start too, not only about firewalld. Did you set up ufw with an older version? Its lines left IGMP out: add the line above.

## Dropouts

The history has a line for each gap of 20 ms or more. Then ask:

- **Are packets lost?** (`lost` in the counts or the [metrics](Monitoring).) Look at cables, the switch and Wi-Fi.
- **"Margin low"?** Packets come late. On the switch, turn on the AES67 profile, or quality of service.
- **"The input device stopped for about 950 ms"?** The sound card of the sender was interrupted, and its sends were silent for that time. Keep heavy work off that computer, or try another sound device. The history says this from 0.1.0-beta.5, for a sound device that the engine opens directly.
- **Packets arrive, but nothing plays?** From 0.1.0-beta.5 that counts as a dropout too, and the history says so after 2 seconds. Look at the sound device of the computer that plays.
- **"Resyncing"?** The sound device and the stream disagree on time. Try another output device.
- **At the sender?** Look at the sender's own history.

## All sends fall silent for a second (Linux)

This was a fault of Anyway Route on Linux, a Raspberry Pi included, **up to 0.1.0-beta.4**. Update to 0.1.0-beta.5, then [change the engine over](Install-on-Linux#look-after-it).

What you noticed: every send of that computer stops at the same moment, for about a second, and comes back by itself. The log says nothing. It comes when the computer sends more than one stream from a sound card that it opens directly. The more streams for each processor core, the more often: on a Raspberry Pi 5 with six streams, about every five minutes.

Cannot update yet? Send fewer streams from one computer. That makes it rarer.

## What I receive goes back out to the network (Linux)

This was a fault of [the sound card](The-sound-card#linux) **up to 0.1.0-beta.4**. It could happen when you, or a program, moved the stream "network to speakers" into the card itself. Update to 0.1.0-beta.5, then change the engine over.

## A send does not go out

- **Wi-Fi?** Sends need a cable. `--send-on-wifi` allows it, with high latency.
- **No clock?** With `--no-serve` and no other clock on the network, sends wait.
- **No input?** Without the sound card, choose the input with `--input-device`.
- **`conflict`?** Another device uses that address. Open the engine and click **NEW** beside the send.
- **It was switched off after an update.** Since 0.1.0-beta.1 a send of the computer's own input, such as a microphone, is switched off once. Turn it on again if you want it.

## My routes are gone

The page shows "patch unreadable" or "patch recovered". See [The patch file](Write-a-patch-file#if-the-file-is-damaged). After going back to an older version: [the table there](Write-a-patch-file#going-back-to-an-older-version).

## It will not start

| It says | Do |
|---|---|
| Another engine uses the patch file | Stop the other one. Perhaps the service runs already |
| The AES70 port is taken | The same, or `--port 65010` |
| `Operation not permitted`, in a container | Add `--cap-add SYS_NICE --cap-add NET_BIND_SERVICE` |
| It waits for an address | The cable is out, or the name after `--interface` is wrong |
| `libasound.so.2: cannot open` | Install `libasound2` (Debian, Ubuntu), `libasound2t64` (their newest versions) or `alsa-lib` |

## Check the network itself

[`anyway doctor`](https://github.com/Anyway-Audio/anyway-stream/wiki/Troubleshooting#first-run-anyway-doctor), from Anyway Stream, tests the computer and the network and suggests fixes.

## Still stuck

Open an issue: <https://github.com/Anyway-Audio/anyway-route/issues>. Say what you did, and add the lines of the log. First replace addresses and names you want to keep private. Report security problems privately: [SECURITY.md](https://github.com/Anyway-Audio/anyway-route/blob/main/SECURITY.md).
