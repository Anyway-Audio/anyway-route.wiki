# Install on a Mac

For a Mac with Apple silicon (M1 or later). It runs while you are logged in.

Connect the Mac to the audio network by cable. A USB or Thunderbolt adapter is fine.

## Pick one way

| Way | You get |
|---|---|
| **The installer package** | The program **and** the Anyway Card, a sound device every program can use. What is routed to this Mac goes to the card. To hear it on the speakers, route it to Speakers in the grid (new in 0.1.0-beta.7, not yet heard on a real Mac) |
| **Homebrew** or **the install line** | The program only. It plays on the Mac's own sound output |

Use one of them, not two.

### The installer package

Download `anyway-route-0.1.0-beta.7-aarch64-apple-darwin.pkg` from the [releases page](https://github.com/Anyway-Audio/anyway-route/releases) and open it. It is signed and notarized by Apple. All sound stops for a moment while it installs, because Core Audio restarts.

### Homebrew

```
brew install anyway-audio/tap/anyway-route
brew services start anyway-route
```

### The install line

```
curl -fsSL https://raw.githubusercontent.com/Anyway-Audio/anyway-route/main/scripts/install.sh | sh
```

It does not ask for your password.

## Allow it on the network

macOS may ask to let *anyway-route* find devices on your local network. Click **Allow**. If the firewall is on, allow incoming connections too.

Missed it? System Settings, **Privacy & Security**, **Local Network**: turn on *anyway-route*.

## Find the page

The install line prints it. Otherwise:

```
grep 'web:' ~/Library/Logs/anyway-route/output.log              # package or install line
grep 'web:' "$(brew --prefix)/var/log/anyway-route.log"         # Homebrew
```

Next: [Your first route](Your-first-route), or [The sound card](The-sound-card).

## Look after it

| To | Do |
|---|---|
| Update | Open the newer package, run the install line again and type what it prints, or `brew upgrade anyway-route && brew services restart anyway-route` |
| See what it does | `tail -n 40 ~/Library/Logs/anyway-route/output.log` |
| Restart | `launchctl kickstart -k gui/$(id -u)/audio.anyway.route` |
| Stop until the next login | `launchctl bootout gui/$(id -u)/audio.anyway.route` |
| Remove (install line) | The install line with `\| sh -s -- --uninstall` at its end |
| Remove (Homebrew) | `brew services stop anyway-route && brew uninstall anyway-route` |
| Remove (package) | `sudo sh /usr/local/share/anyway-route/uninstall.sh` |

Your routes stay in `~/Library/Application Support/Anyway Route`.
