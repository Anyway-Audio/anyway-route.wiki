# Run the engine

The installers run `anyway-route` for you as a service. This page is for changing its options, or running it by hand.

## Give the service options

**Linux and Raspberry Pi.** Put them on one line in `~/.config/anyway-route/service.env`, and keep what is already there:

```
ANYWAY_ROUTE_ARGS=--card virtual --interface eth0
```

Then:

```
systemctl --user restart anyway-route
```

**Mac.** Add them after `run` under `ProgramArguments` in `~/Library/LaunchAgents/audio.anyway.route.plist`, then restart it (see [Install on a Mac](Install-on-a-Mac#look-after-it)). Installing the package again writes this file anew.

## The options people use

| Option | What it does |
|---|---|
| `--interface eth0` | Use this network, by name or address. Without it, the engine picks a wired one |
| `--device "USB"` | Play on this sound output, by part of its name |
| `--input-device "USB"` | Send from this sound input |
| `--card virtual`, `device`, `null` | See [The sound card](The-sound-card) |
| `--no-speakers` | Leave out all of the computer's own sound outputs (every system). See [The sound card](The-sound-card#sound-outputs) |
| `--name "Studio"` | The engine's name, for a new patch |
| `--domain 0` | The PTP domain, 0 to 127 |
| `--no-serve` | Never lead the clock |
| `--ptp never` | Use no PTP at all. Streams are timed by their own packets |
| `--ptp-max-step 100` | Do not follow a jump of the leader's time over 100 ms. See "Step held" in [Clocks and alarms](Clocks-and-alarms) |
| `--second-interface ADDRESS` | The second network. See [Redundant routes](Redundant-routes) |
| `--send-on-wifi` | Allow sends on Wi-Fi, with high latency |
| `--metrics 9100` | See [Monitoring](Monitoring) |
| `--nmos` | See [NMOS](NMOS) |
| `--read-only` | Take changes, keep none of them |
| `--pinned` | Take no changes. The patch file decides |
| `--web 8080`, `--no-web` | The page's port, or no page |
| `--profile small` | For a device with little memory. [Below](#small-devices) |
| `--watchdog-sound 10` | Start again when the sound card has stood still for 10 seconds. Only as a service, and not for a sound device that the engine opens directly |
| `--no-page` | Serve no page, but let the page of another engine control this one. For a small device |

`anyway-route run --help` lists every one.

> **Security: do you use `--dns-server` and `--dns-domain`?** Not on a network you do not trust: in Anyway Route 0.1.0-beta.3 and older, somebody on it could forge the server's answers and put streams of their own in the list. 0.1.0-beta.5 checks the answers: update. The rest: [Anyway Stream's wiki](https://github.com/Anyway-Audio/anyway-stream/wiki/Receive-a-stream#if-you-use---dns-domain).

## Memory limits

This is for engines that run as a system service on a small board.

**Did you set `MemoryHigh=`? Take it out.** Our own guide advised it before. An engine that needs a little more is not restarted but held up, and can fall silent for good.

1. `sudo systemctl edit anyway-route`
2. Delete the line with `MemoryHigh=`, and save.
3. `sudo systemctl restart anyway-route`

`MemoryMax=` may stay, but not under `160M`. Past it, the engine is ended and started again.

On Linux, the system service also keeps its memory from being moved to the disk, from 0.1.0-beta.6. As your own user it mostly may not, and says so once at the start. [How to allow it](https://github.com/Anyway-Audio/anyway-route/blob/v0.1.0-beta.6/docs/service.md).

## Small devices

`--profile small` makes the engine hold less. It takes at most 31 MB, against 221 MB (measured on a PC and on a Raspberry Pi 5, with everything full).

| | Small | Ordinary |
|---|---|---|
| Streams played | 8 | 32 |
| Sends | 4 | 16 |
| Devices listed | 128 | 1,024 |
| Controllers at once | 6 | 16 |

If your patch has more, the first ones run. An alert names the others, and the patch file stays as it is.

## By hand

```
anyway-route devices
anyway-route run --interface eth0
```

Stop with Ctrl-C. On Linux, PTP needs a right that the installers give and a hand-made copy lacks:

```
sudo setcap cap_net_bind_service,cap_sys_nice+ep ~/.local/bin/anyway-route
```

Two engines cannot use one patch file. The second one stops and says so.

## Where things are

| | Linux, Raspberry Pi | Mac | Windows |
|---|---|---|---|
| Patch file | `~/.config/anyway-route/patch.toml` | `~/Library/Application Support/Anyway Route/patch.toml` | `%APPDATA%\Anyway Route\patch.toml` |
| History | `patch.log` beside it | the same | the same |
| Service log | `journalctl --user -u anyway-route` | `~/Library/Logs/anyway-route/output.log` | `%LOCALAPPDATA%\Anyway Route\output.log` |

A box with no desktop, as a system service: [docs/service.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/service.md).
