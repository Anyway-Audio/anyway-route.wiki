# The patch file

Each engine keeps its routes and sends in one file, `patch.toml`. It writes the file for you. You need this page only to back it up, copy it, mend it, or write one by hand.

Where it is: [Run the engine](Run-the-engine#where-things-are).

## Rules

- **Stop the engine before you edit.** It reads the file once, at start. Changes made while it runs are lost.
- Delete the last line, `# crc32 ...`, when you edit by hand. If you leave it, the engine still reads the file, and warns.
- Channels, inputs and outputs count from **1**.
- One engine to a file.

## Back up, and copy

Stop the engine and copy `patch.toml`. Do not give two running engines one copy: their sends would then share names and addresses.

## An example

```toml
version = 3
name = "Hall"
outputs = ["Left", "Right"]
inputs = ["In 1", "In 2"]
last_id = 2

[[subscription]]
id = 1
label = "Stage left"
name = "Stage"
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
sdp = ""

[[send]]
id = 2
uid = "00112233445566778899aabbccddeeff"
session_id = 1234567890
name = "Hall mics"
enabled = true
group = "239.69.12.34"
port = 5004
sources = [1, 2]

[send.format]
encoding = "L24"
sample_rate = 48000
frames_per_packet = 48
```

This file was read by the released crate, version 0.1.0-beta.6.

| Field | Meaning |
|---|---|
| `outputs`, `inputs` | One name a channel |
| `clock_role` | `auto` (the default), `primary` or `backup` |
| `[card]` | Set by `--card virtual` or `null`: how many outputs and inputs |
| `[[subscription]]` | A stream to receive. `name` must match the stream's name exactly |
| `[[subscription.map]]` | Stream `channel` plays on `output` |
| `[[subscription.path]]` | One path, or two. `sdp` is the last known description. The engine fills it in |
| `[[send]]` | A stream to send. `sources` are the inputs, in channel order |
| `group`, `port` | Where it is sent: 239.69.0.1 to 239.69.255.254 |

Most 32 subscriptions and 16 sends. Every field: [docs/patch-file.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/patch-file.md).

## If the file is damaged

The engine uses `patch.toml.previous`, the file before the last change. It keeps the damaged one as `patch.toml.damaged` and says so in an alert. At most the last change is lost.

If both are damaged, it starts empty and keeps them for you. Put your backup in place and restart.

## Going back to an older version

| The file's `version` | Written when | Read by |
|---|---|---|
| 3 | Nothing below applies | 0.1.0-alpha.2 and later |
| 4 | The engine has a sound card (`virtual` or `null`) | 0.1.0-alpha.3 and later |
| 5 | The engine has a location | 0.1.0-beta.3 and later |
| 6 | The engine knows its computer's sound outputs | 0.1.0-beta.7 and later |

An older program does not read a newer file. It starts empty and leaves the file alone. The engine keeps the last file of each older version beside it: `patch.toml.v3`, `.v4` or `.v5`. Stop the engine and copy that one over `patch.toml`. What changed since is lost.

The format of versions 2, 3, 4 and 5 is frozen.
