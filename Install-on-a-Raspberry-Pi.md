# Install on a Raspberry Pi

For a Raspberry Pi 4 or 5. The Pi becomes a player you can route to, and serves the routing page.

## You need

- The Pi, its power supply, and a microSD card of 16 GB or more.
- An Ethernet cable to your audio switch.
- To hear it: a USB audio interface, or HDMI. The Pi 5 has no headphone socket.
- Another computer with [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

## 1. Prepare the card

1. In Imager, choose your Pi, then **Raspberry Pi OS (64-bit)**. *Lite (64-bit)* is fine for a Pi with no screen. The 32-bit one will not work.
2. Choose **Edit settings**. Set a hostname (say `studio-pi`), a username and a password. On **Services**, turn on SSH.
3. Write the card. Put it in the Pi. Connect the cable, then the power.

## 2. Open a terminal

On the Pi itself, or from another computer:

```
ssh yourname@studio-pi.local
```

## 3. Install

```
curl -fsSL https://raw.githubusercontent.com/Anyway-Audio/anyway-route/main/scripts/install.sh | sh
```

It asks for your password once. At the end it prints the routing page's address.

**To play on a USB interface or HDMI with Raspberry Pi OS Lite**, add `--card device`. Without it a Lite system gets no sound card, and only sends, receives and serves the page:

```
curl -fsSL https://raw.githubusercontent.com/Anyway-Audio/anyway-route/main/scripts/install.sh | sh -s -- --card device
```

**Or with apt**, so it updates with the system: follow [Debian and Ubuntu: apt](Install-on-Linux#debian-and-ubuntu-apt). On Lite, install `anyway-route`: it uses the Pi's default sound device.

## 4. Open the page

From any browser on the network: the address it printed, or `http://studio-pi.local:8080/`. Then make [your first route](Your-first-route).

## Tips

- **Which sound device?** `~/.local/bin/anyway-route devices` lists them. Choose one as in [Run the engine](Run-the-engine#give-the-service-options).
- **The clock:** the network ports of a Pi 5, CM4 and CM5 can stamp PTP themselves, which is more exact. For a Pi that keeps time for the whole network, see [Anyway Clock](https://github.com/Anyway-Audio/anyway-clock/wiki).
- **Load:** on a Pi 5, Anyway Stream used about 1 % of one core to receive two channels.
- **Power cuts:** the patch file is saved so that a cut leaves the old one or the new one, whole.

Update, stop and remove: [as on Linux](Install-on-Linux#look-after-it).
