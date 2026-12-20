# Install on a Linux computer

For a desktop or laptop with Ubuntu 22.04 or later, Debian 12 or later, or a current Fedora, on a 64-bit Intel, AMD or ARM processor. Anyway Route runs as your user and plays through your normal sound output.

## You need

- The computer connected to your audio network **by an Ethernet cable**. (On Wi-Fi it can receive and serve the page, but it will not send.)
- Speakers or headphones on the computer.
- `curl`, which most systems have. If not: `sudo apt install curl` (Ubuntu, Debian) or `sudo dnf install curl` (Fedora).

## 1. Install Anyway Route

Open a **Terminal**, copy this line into it and press Enter:

```
curl -fsSL https://raw.githubusercontent.com/Anyway-Audio/anyway-route/main/scripts/install.sh | sh
```

It downloads Anyway Route, checks it, installs it in your home folder and starts it. On the way it asks for **your password once** (through `sudo`) to:

- let Anyway Route use the network ports that keep audio in time (PTP), and give it priority for audio;
- on Fedora, open those ports in the firewall.

It says why before asking. Nothing else runs as administrator.

If it stops with *the sound library (ALSA) is not installed*, install the package it names and run the line again.

At the end it prints where the routing page is, for example:

```
The routing page, in a browser on a phone or computer on this network:
  http://192.0.2.10:8080/   (by address: always works)
  http://my-laptop.local:8080/   (by name)
  http://anyway.local:8080/   (by name: whichever Anyway Route engine holds it)
```

**Write down or bookmark the first address** (yours will have other numbers). The names are easier, but some phones, ChromeOS, and Chrome with *Use secure DNS* turned on cannot open them; the address always works.

Anyway Route now starts by itself when the computer starts, even before you log in.

### Or with apt

On Debian, Ubuntu or another apt system, instead of the install line (a package that updates with the system, and starts as your service from boot; `sudo` asks for your password). It uses the sound device, not the Anyway Route sound card below: for the card, use the install line.

```
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://anyway-audio.github.io/apt/anyway-archive-keyring.gpg | sudo tee /etc/apt/keyrings/anyway-archive-keyring.gpg >/dev/null
printf 'Types: deb\nURIs: https://anyway-audio.github.io/apt\nSuites: stable\nComponents: main\nSigned-By: /etc/apt/keyrings/anyway-archive-keyring.gpg\n' | sudo tee /etc/apt/sources.list.d/anyway.sources
sudo apt update
sudo apt install anyway-route
```

To check the key first: `gpg --show-keys /etc/apt/keyrings/anyway-archive-keyring.gpg` shows the fingerprint `E013 795F 7B52 6971 474A  F4A6 93A2 C6F3 F159 C694` (`gpg` prints it without the spaces). Its routing page's address: `journalctl --user -u anyway-route -o cat | grep 'web:'` (if that shows nothing yet, wait a few seconds; or open `http://<this computer's name>.local:8080/`, which the install printed).

### Or with dnf

On Fedora, RHEL 9, AlmaLinux 9 or Rocky Linux 9, instead of the install line: a package from the Fedora COPR repository, which updates with `dnf upgrade` and starts as your service from boot (`sudo` asks for your password). On RHEL, AlmaLinux and Rocky Linux, first `sudo dnf install 'dnf-command(copr)'`. It uses the sound device, not the Anyway Route sound card below: for the card, use the install line.

```
sudo dnf copr enable anyway-audio/anyway-route
sudo dnf install anyway-route
```

Its routing page's address: `journalctl --user -u anyway-route -o cat | grep 'web:'`.

Use one of these, the install line, apt or dnf, not more than one: to switch, first remove the one you have (below).

## 2. Check it is running

Open the first address (the one with numbers) in your browser. You should see the routing page, with this computer's name on it.

If the page does not open, see [Troubleshooting](Your-first-route#troubleshooting).

Next: [Your first route](Your-first-route).

## Update or remove

- **Update:** run the install line of step 1 again (apt: `sudo apt update && sudo apt upgrade`; dnf: `sudo dnf upgrade`).
- **See what it is doing:** `journalctl --user -u anyway-route -e`
- **Stop it / start it:** `systemctl --user stop anyway-route` / `systemctl --user start anyway-route`
- **Remove it (apt):** `sudo apt remove anyway-route`
- **Remove it (dnf):** `sudo dnf remove anyway-route`
- **Remove it (install line):**

  ```
  curl -fsSL https://raw.githubusercontent.com/Anyway-Audio/anyway-route/main/scripts/install.sh | sh -s -- --uninstall
  ```

  Your routing is kept in `~/.config/anyway-route` in case you install it again.

## If you have more than one network

Anyway Route picks the network by itself: a wired one first. To choose, put the interface's name (as `ip -br addr` lists it) in a settings file, then restart it:

```
mkdir -p ~/.config/anyway-route
echo 'ANYWAY_ROUTE_ARGS=--interface eth1' > ~/.config/anyway-route/service.env
systemctl --user restart anyway-route
```


This page mirrors [docs/getting-started/linux.md](https://github.com/Anyway-Audio/anyway-route/blob/main/docs/getting-started/linux.md) in the repository; if they differ, the repository is right.
