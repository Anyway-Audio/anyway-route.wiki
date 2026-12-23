# Install on Linux

For 64-bit Intel, AMD and ARM computers. Use **one** of the ways below, not two.

| Your system | Use |
|---|---|
| Fedora, Debian 12+, Ubuntu 22.04+, Arch: quickest | [The install line](#the-install-line) |
| Fedora, RHEL 9, AlmaLinux 9, Rocky Linux 9 | [dnf](#fedora-and-rhel-9-family-dnf) |
| Debian 12+, Ubuntu 22.04+ | [apt](#debian-and-ubuntu-apt) |
| Arch | [pacman](#arch-pacman) |
| Alpine, containers | [The install line](#alpine-and-containers) |
| With Homebrew | [brew](#homebrew) |

**Two packages.** `anyway-route-desktop` has the [sound card](The-sound-card) that programs can play to. `anyway-route` is the same program without it, for servers and computers with no PipeWire. Installing one replaces the other.

## The install line

```
curl -fsSL https://raw.githubusercontent.com/Anyway-Audio/anyway-route/main/scripts/install.sh | sh
```

It needs glibc 2.35 or later, or Alpine. RHEL 9, AlmaLinux 9 and Rocky Linux 9 have an older one: use [dnf](#fedora-and-rhel-9-family-dnf) there.

It installs in your home folder and starts at boot. It asks for your password once, to let the program keep time (PTP ports 319 and 320, real-time priority) and, on Fedora, to open the firewall. On PipeWire desktops it sets up the sound card.

## Fedora and RHEL 9 family: dnf

```
sudo dnf install 'dnf-command(copr)'      # RHEL, AlmaLinux, Rocky only
sudo dnf copr enable anyway-audio/anyway-route
sudo dnf install anyway-route-desktop
```

The packages come from Fedora's COPR, which builds and signs them. Then open the firewall: [Firewalls and switches](https://github.com/Anyway-Audio/anyway-stream/wiki/Firewalls-and-switches#firewalld-fedora-rhel).

## Debian and Ubuntu: apt

```
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://anyway-audio.github.io/apt/anyway-archive-keyring.gpg | sudo tee /etc/apt/keyrings/anyway-archive-keyring.gpg >/dev/null
printf 'Types: deb\nURIs: https://anyway-audio.github.io/apt\nSuites: stable\nComponents: main\nSigned-By: /etc/apt/keyrings/anyway-archive-keyring.gpg\n' | sudo tee /etc/apt/sources.list.d/anyway.sources
sudo apt update
sudo apt install anyway-route-desktop
```

**Ubuntu 22.04:** install `anyway-route` instead. Its PipeWire is too old for the desktop package.

To check the key: `gpg --show-keys /etc/apt/keyrings/anyway-archive-keyring.gpg` must show `E013795F7B526971474AF4A693A2C6F3F159C694`.

With ufw on, add the [ufw rules](https://github.com/Anyway-Audio/anyway-stream/wiki/Firewalls-and-switches#ufw-ubuntu-debian), the `igmp` one too.

## Arch: pacman

```
key=$(mktemp)
curl -fsSL -o "$key" https://anyway-audio.github.io/pacman/anyway-pacman-key.asc
gpg --show-keys "$key"
```

The fingerprint must be `0A395FE1B1EBF7369B29B554270D388DF6327D59`. Only then:

```
sudo pacman-key --add "$key"
sudo pacman-key --lsign-key 0A395FE1B1EBF7369B29B554270D388DF6327D59
printf '\n[anyway]\nSigLevel = Required DatabaseRequired\nServer = https://anyway-audio.github.io/pacman/$arch\n' | sudo tee -a /etc/pacman.conf
sudo pacman -Syu anyway-route-desktop
```

## Alpine and containers

`apk add curl`, then the install line. It picks a static program that needs no libraries. It has no sound card, and Alpine has no systemd, so it prints how to start it by hand:

```
~/.local/bin/anyway-route run --card null
```

In a container, give it `--cap-add NET_BIND_SERVICE --cap-add SYS_NICE`. Docker's and Podman's defaults leave `SYS_NICE` out, and then the program refuses to start with "Operation not permitted".

## Homebrew

```
brew install anyway-audio/tap/anyway-route
brew services start anyway-route
```

Run the `setcap` line it prints, after each upgrade too. It needs the system's ALSA library (`libasound2`, or `libasound2t64`).

## Find the page

```
journalctl --user -u anyway-route -o cat | grep 'web:'
grep 'web:' "$(brew --prefix)/var/log/anyway-route.log"      # Homebrew
```

Next: [Your first route](Your-first-route).

## Look after it

| To | Do |
|---|---|
| Update | The install line again, or `sudo dnf upgrade`, `sudo apt update && sudo apt upgrade`, `sudo pacman -Syu` |
| Change over to the new version | `systemctl --user restart anyway-route`. The sound stops for a few seconds |
| Ask which version runs | `anyway-route status` |
| See what it does | `journalctl --user -u anyway-route -e` |
| Stop, start | `systemctl --user stop anyway-route`, `systemctl --user start anyway-route` |
| Remove (package) | `sudo dnf remove`, `sudo apt remove` or `sudo pacman -R`, with the package's name |
| Remove (install line) | The command below |

```
curl -fsSL https://raw.githubusercontent.com/Anyway-Audio/anyway-route/main/scripts/install.sh | sh -s -- --uninstall
```

Your routes stay in `~/.config/anyway-route`. **An update stops nothing,** from 0.1.0-beta.5. The engine goes on with the old version until you change it over, so you choose when. The update prints the command. For a system service, it is `sudo systemctl restart anyway-route`.

**Going from the install line to a package:** run that command first.

**Who built the file you downloaded?** From 0.1.0-beta.5 you can check that our release workflow did: [Checking a download](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/verifying-downloads.md).

Options such as another interface: [Run the engine](Run-the-engine#give-the-service-options).
