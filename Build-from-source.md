# Build from source

You need this only for a computer with no ready-made program, or to change the code.

## You need

- Rust 1.95 or later.
- **Fedora:** `sudo dnf install gcc pkgconf-pkg-config alsa-lib-devel git`
- **Debian, Ubuntu, Raspberry Pi OS:** `sudo apt install build-essential pkg-config libasound2-dev git`
- **Mac:** `xcode-select --install`

For the Linux sound card also `pipewire-devel clang-devel` (Fedora) or `libpipewire-0.3-dev libclang-dev` (Debian, Ubuntu 22.10 or later).

## From crates.io

```
cargo install anyway-route-cli --version 0.1.0-beta.3 --locked
cargo install anyway-route-cli --version 0.1.0-beta.3 --locked --features pipewire    # with the Linux sound card
```

The program is `~/.cargo/bin/anyway-route`.

## From the repository

```
git clone https://github.com/Anyway-Audio/anyway-route && cd anyway-route
git checkout v0.1.0-beta.3
cargo build --release -p anyway-route-cli
```

The program is `target/release/anyway-route`. Without the `git checkout` you build work that is not released.

## Then

Both ways give you the program only, with no service. On Linux, let it keep time, after each build:

```
sudo setcap cap_net_bind_service,cap_sys_nice+ep ~/.cargo/bin/anyway-route
```

Run it: [Run the engine](Run-the-engine#by-hand). Make it a service: [docs/service.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/service.md).
