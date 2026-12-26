# Try it on Windows (not supported yet)

It has run on one Windows 11 computer. There it sent and received for 30 minutes on a wired network, and lost nothing. **No sound card has been tried:** it sent only silence, and played to none. Install it only to help find what breaks, and tell us in [GitHub issues](https://github.com/Anyway-Audio/anyway-route/issues).

For Windows 10 or 11 on a 64-bit Intel or AMD processor. Set the network to **Private** first (Settings, Network & internet).

## With the installer

1. From the [newest release](https://github.com/Anyway-Audio/anyway-route/releases), download `anyway-route-0.1.0-beta.7-x86_64-pc-windows-msvc.msi`.
2. Open it. It is not signed, so Windows warns: **More info**, **Run anyway**, then **Yes**.

It starts at each sign-in, opens the firewall on private networks, and adds **Anyway Route** to the Start menu. That entry opens the page.

## Or with PowerShell

```
irm https://raw.githubusercontent.com/Anyway-Audio/anyway-route/main/scripts/install.ps1 -OutFile install-anyway-route.ps1
powershell -ExecutionPolicy Bypass -File .\install-anyway-route.ps1
```

It prints the page's address. Use one way, not both. winget does not have it yet: the package is in review.

There is no Anyway Route sound card on Windows.

## Look after it

| To | Do |
|---|---|
| Update | Open the newer `.msi`, or run the two PowerShell lines again |
| See what it does | Open `%APPDATA%\Anyway Route\patch.log` in Notepad |
| Remove (installer) | Settings, Apps, **Anyway Route**, Uninstall |
| Remove (PowerShell) | `powershell -ExecutionPolicy Bypass -File .\install-anyway-route.ps1 -Uninstall` |

Your routes stay in `%APPDATA%\Anyway Route`.
