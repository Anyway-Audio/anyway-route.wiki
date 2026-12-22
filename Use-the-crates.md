# Use the crates

For Rust programmers. Most people want the `anyway-route` program, not these.

| Crate | What it holds |
|---|---|
| [`anyway-route-core`](https://docs.rs/anyway-route-core/0.1.0-beta.3) | The patch, the patch file, the history, the routing logic and the AES70 face. No sound device needed. Without the feature `engine` it builds for a web page |
| [`anyway-route`](https://docs.rs/anyway-route/0.1.0-beta.3) | The engine: receives, plays and sends |
| [`anyway-route-cli`](https://crates.io/crates/anyway-route-cli) | The program |

Rust 1.95 or later. Name the exact version, as any beta may change the API:

```
cargo add anyway-route-core@=0.1.0-beta.3
```

## Read a patch file

Compiled and run against 0.1.0-beta.3:

```rust
use anyway_route_core::store::{Loaded, Store, default_path};

fn main() {
    let path = std::env::args_os().nth(1).map_or_else(default_path, Into::into);
    match Store::at(path).load() {
        Loaded::Patch(patch) | Loaded::Recovered(patch, _) => {
            println!("{}", patch.name);
            for s in &patch.subscriptions {
                println!("receives {:?}, enabled: {}", s.name, s.enabled);
            }
            for s in &patch.sends {
                println!("sends {:?} to {}:{}", s.name, s.group, s.port);
            }
        }
        Loaded::Absent => println!("no patch file yet"),
        Loaded::Unreadable(why) => println!("cannot read it: {why}"),
    }
}
```

`load` changes nothing on disk. Do not write a patch file while an engine uses it.

## Talk to a running engine

You do not need these crates. Any AES70 controller will do. In Rust, use [Anyway Control's crates](https://github.com/Anyway-Audio/anyway-control/wiki/Pick-a-crate). The objects: [Control it over AES70](Control-it-over-AES70).

## Build on the audio instead

To send and receive streams without the patch, use [Anyway Stream's crates](https://github.com/Anyway-Audio/anyway-stream/wiki/Use-the-crates).
