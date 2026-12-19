# Write a patch file

Anyway Route remembers what it receives and what it sends in one TOML file, `patch.toml`. Normally Anyway Route writes it for you: you patch over AES70 and every change is saved. You can also write or edit one by hand.

## Rules

- **Edit only with Anyway Route stopped.** The engine reads the file once, at start. Changes made while it runs are not noticed, and the next save replaces them.
- **One engine to a file.** A second engine on the same patch file refuses to start.
- Each save writes a temporary file, copies the current file to `patch.toml.previous`, then renames the temporary over `patch.toml`.
- Channel, output and input numbers start at **1**.
- If the file cannot be read, the engine starts with an empty patch, says why in its history, and never saves over the bad file.
- The version is **2**. A version 1 file (receiving only) is read and migrated at the next save, which keeps the exact old bytes as `patch.toml.v1`. A file with a version above 2 is refused.
- An Anyway Route that only knows version 1 cannot read version 2. To go back, stop Anyway Route and copy `patch.toml.v1` over `patch.toml`. Whatever was added since is lost.

## An example

```toml
version = 2
name = "Example Engine"
device = "Example Interface"
outputs = ["Out 1", "Out 2", "Out 3", "Out 4"]
input_device = "Example Interface"
inputs = ["In 1", "In 2"]
default_send_decided = true
last_id = 3

[[subscription]]
id = 1
label = "Stage left"
name = "Example Stage"
enabled = true
last_ptp = true
redundant_set = 0

[[subscription.map]]
output = 1
channel = 1

[[subscription.map]]
output = 2
channel = 2

[[subscription.path]]
endpoint = 1
sdp = "v=0\r\ns=Example Stage\r\n"

[[send]]
id = 3
uid = "00112233445566778899aabbccddeeff"
session_id = 1234567890
name = "example-host"
enabled = true
group = "239.69.12.34"
port = 5004
sources = [1, 2]

[send.format]
encoding = "L24"
sample_rate = 48000
frames_per_packet = 48
```

This is the repository's own example, trimmed to one subscription.

## What the fields mean

**Top level**

| Field | Meaning |
|---|---|
| `version` | 2 |
| `name` | The engine's name, shown by the AES70 device manager |
| `device` | Part of the sound output device's name. Left out means the default output |
| `outputs` | One name per output of the device |
| `input_device`, `inputs` | The same for the input device |
| `last_id` | The highest ID ever used. New IDs start above it |

**`[[subscription]]`** (at most 32): a stream the engine receives.

| Field | Meaning |
|---|---|
| `id` | 1 and up. Also the AES70 endpoint ID of path 1 |
| `label` | A name for people |
| `name` | The stream's session name (SDP `s=` line), matched exactly |
| `enabled` | Whether the engine should receive it |
| `[[subscription.map]]` | One `output` and `channel` per entry: stream channel plays on that output. An output appears in only one subscription |
| `redundant_set` | 0 = none. Subscriptions sharing a number are one redundant stream (ST 2022-7) |
| `[[subscription.path]]` | One or two paths (two for a redundant stream: the engine receives both and plays them as one). `sdp` is the last known description |

**`[[send]]`** (at most 16): a stream the engine sends from the input device.

| Field | Meaning |
|---|---|
| `uid`, `session_id` | Made once, never changed. Unique |
| `name` | The stream's session name. Unique |
| `group`, `port` | An IPv4 multicast group in 239.69.0.1 to 239.69.255.254, unique, and a UDP port (Anyway Route makes it 5004) |
| `sources` | The inputs the stream carries, 1 to 8, in channel order |
| `[send.format]` | `encoding` ("L24"), `sample_rate` (48000) and `frames_per_packet` (48, which is 1 ms) |

A fuller table of every field and rule is in [docs/patch-file.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/patch-file.md).

## Limits that refuse a file

Names, labels and identities hold at most 255 characters and no control characters. A path's `sdp` holds at most 4096 bytes. At most 32 subscriptions and 16 sends. Two subscriptions on one output, a repeated id, a channel of 0, two sends with one group, or a send that takes an input the device does not have, all make the file unreadable.

## A default send

A store that has never had a send gets one, taking inputs 1 and 2 (or 1, if the device has one input), named after the computer. A migrated version 1 file is never given a send.

## Frozen

Version 2 will be frozen from the first beta, and the repository's tests already hold it to that. That means field names, types and meaning, the refusal rules and the file layout do not change within version 2. New optional fields may be added. Version 3 would only come when something cannot be added that way.

Draws on: [docs/patch-file.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/patch-file.md).
