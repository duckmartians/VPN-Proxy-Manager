<h1 align="center">VPN Proxy Manager</h1>

<p align="center"><b>A Windows and macOS app that turns WireGuard VPN configs into local SOCKS5 and HTTP proxies. Run many at once, each on its own port with its own exit IP, without changing the network of the whole machine.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-setup.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white"></a>
  <a href="https://apps.microsoft.com/detail/XPDL3R9QLRCS3Z"><img alt="Get it from Microsoft Store" src="https://img.shields.io/badge/Download-Microsoft%20Store-0067B8?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-mac-arm64.dmg"><img alt="Download for Mac Apple Silicon" src="https://img.shields.io/badge/Download-Mac%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-mac-intel.dmg"><img alt="Download for Mac Intel" src="https://img.shields.io/badge/Download-Mac%20Intel-555555?style=for-the-badge&logo=apple&logoColor=white"></a>
</p>

<p align="center">
  Made by <b>duckmartians</b> ·
  <a href="https://duckspace.net/en/vpn-proxy-manager/">Product page</a> ·
  <a href="https://duckspace.net">duckspace.net</a> ·
  <a href="https://www.youtube.com/@duckmartians">YouTube</a> ·
  <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a>
</p>

<p align="center"><img src="docs/screenshots/cover.webp" alt="Every app takes its own exit" width="900"></p>

<p align="center">
  <img src="docs/screenshots/main.webp" alt="Main window" width="32%">
  <img src="docs/screenshots/groups.webp" alt="Groups and limits" width="32%">
  <img src="docs/screenshots/add.webp" alt="Adding .conf files" width="32%">
</p>

<p align="center">
  <img src="docs/screenshots/menu.webp" alt="Menu of one proxy" width="32%">
  <img src="docs/screenshots/light.webp" alt="Light and dark themes" width="32%">
  <img src="docs/screenshots/settings.webp" alt="Settings" width="32%">
</p>

---

## Install

### Windows

1. Download **[VPN-Proxy-Manager-setup.exe](https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-setup.exe)** (Windows 10 or 11, 64-bit). The installer is signed by **DUCKMARTIANS**. Or install it from the **[Microsoft Store](https://apps.microsoft.com/detail/XPDL3R9QLRCS3Z)**.
2. Run it. It installs for your Windows account only, no administrator rights needed.
3. The app opens in English. Pick your language and light or dark look in **Settings**.

### macOS

1. Download the file for your Mac (macOS 11 Big Sur or later):
   - Apple Silicon (M1, M2, M3, M4...): **[VPN-Proxy-Manager-mac-arm64.dmg](https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-mac-arm64.dmg)**
   - Intel: **[VPN-Proxy-Manager-mac-intel.dmg](https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-mac-intel.dmg)**

   Not sure which one? Open the Apple menu > **About This Mac**. "Chip: Apple M..." means Apple Silicon, "Processor: Intel" means Intel.
2. Double-click the `.dmg` file. In the window that opens, drag **VPN Proxy Manager** onto the **Applications** folder. Then eject the disk (the ⏏ button next to it in the Finder sidebar).
3. Open **VPN Proxy Manager** from the Applications folder (or Launchpad / Spotlight). Always run it from Applications, not from inside the `.dmg`.
4. The first time, macOS blocks the app because it is not notarized by Apple yet. Allow it once:
   - **macOS 15 Sequoia or later:** click **Done** in the warning, open **System Settings > Privacy & Security**, scroll down to the message about VPN Proxy Manager and click **Open Anyway**, then confirm with your password or Touch ID.
   - **macOS 14 Sonoma or earlier:** in Applications, right-click (or Control-click) **VPN Proxy Manager**, choose **Open**, then click **Open** again.
   - If macOS says the app **"is damaged and can't be opened"**, open **Terminal** and run the command below, then open the app again:

     ```bash
     xattr -dr com.apple.quarantine "/Applications/VPN Proxy Manager.app"
     ```
5. If macOS asks whether VPN Proxy Manager may use its key in your **Keychain**, click **Always Allow**. The app keeps the key that encrypts your configs there.

On a Mac the app lives in the **menu bar** (top right). Closing the window keeps it running there; quit from the menu bar icon.

### Updates

The app checks GitHub for new versions and updates itself. On Windows it runs the new installer; on a Mac it opens the new `.dmg` so you can drag the new version into Applications (replace the old one).

## First run

1. No VPN yet? Open the arrow next to **Add proxy** and choose **Create free Cloudflare WARP proxies**, then skip step 2. Otherwise, in your VPN provider's account page, create a **WireGuard configuration** and download the `.conf` file, one file per server.
2. Click **Add proxy** and pick one or many `.conf` files (or drag them anywhere onto the window, or paste the text). Give them a **group**, usually one group per VPN account.
3. Flip the switch on a row. When the status turns to **Running**, the exit IP and country appear.
4. Click a port chip (**SOCKS5** or **HTTP**) to copy the proxy address, then paste it into the proxy setting of the app you want to route through the VPN.

Only apps that you point at the proxy go through the VPN. Everything else on the machine keeps its normal connection.

## Supported VPN providers

Any provider that exports a standard WireGuard `.conf` file works. The **?** button in the add dialog lists them with a link to each account page.

| Provider | Notes |
|---|---|
| Proton VPN | Tested. The free plan can create many configs but runs one connection at a time: put them in one group with a limit of 1. |
| Mullvad, Surfshark, Windscribe, IVPN, AirVPN | Standard WireGuard configs. |
| Cloudflare WARP | Tested. Free, no account: the app creates WARP proxies itself in one click. The exit IP stays in your own country, and WARP proxies usually share the same exit IP. |
| AmneziaWG (AmneziaVPN) | WireGuard with obfuscation, for networks that block plain WireGuard. |
| Self-hosted WireGuard | Any client `.conf`. |

## Features

- **Many proxies in parallel** - each config gets its own SOCKS5 and HTTP port, assigned automatically. SOCKS5 carries UDP too.
- **Free Cloudflare WARP in one click** - no VPN subscription needed to get started.
- **AmneziaWG** - obfuscated WireGuard configs work alongside normal ones.
- **Groups** - put the proxies of one VPN account in a group. Each group has its own color, a label on every row, and a limit on how many proxies may run at once. **Group view** shows the proxies under their group with start, stop and select-all per group.
- **Rotation within the plan limit** - with rotation on, starting a proxy in a full group stops the one that has run the longest, so the provider never sees more connections than the plan allows.
- **Start all, one by one** - in a group with a limit, **Start all** goes through the proxies in turn: it starts one, waits for a real latency reading, stops it and moves on, then keeps the fastest one running. Different groups run side by side.
- **Bulk add** - select or drop many files (or .zip archives) anywhere on the window, or paste several configs at once, with a shared group and proxy login.
- **Bulk actions** - tick several rows to start, stop, move to a group, set a login, check, copy or delete them together. Drag down the checkbox column to tick many rows, Shift-click selects a range.
- **Duplicate guard** - a config whose WireGuard key is already used by another proxy is refused, since two proxies on one key fight over the connection. Configs with a masked key (`*****`) are refused too.
- **Replace config** - swap in a new `.conf` for a proxy while keeping its name, ports and login.
- **Live status** - exit IP, country, latency, live traffic speed and last handshake for each proxy. A stopped proxy keeps its last latency and exit IP, shown in grey, so you can compare before choosing.
- **Self-healing** - a proxy that loses its connection or whose process dies is restarted automatically.
- **Copy and export** - six proxy string formats, copy one, copy all, or export to a text file.
- **Proxy login** - optional username and password per proxy (with a saved default), and an option to share proxies with other machines on the LAN.
- **Filters and sorting** - by status and by group, sort by name, status, exit IP or latency. Rows only move when you change the sort, not while readings update.
- **LAN safety** - when proxies are shared on the LAN, any proxy without a password is flagged with a one-click fix.
- **Stays out of the way** - starts with Windows (or at Mac login) straight into the tray / menu bar, minimises there and brings back the proxies that were running last time.
- **Light and dark** - follows the system by default, or pick one in Settings.
- **Fits your screen** - the window opens at a size that suits the monitor (Full HD, 2K, 4K, ultrawide) and on the monitor it was on last time.
- **10 languages** - Vietnamese, English, Simplified Chinese, Japanese, Korean, Spanish, Portuguese (Brazil), Russian, French and Indonesian.
- **Speed test** - download 10 MB through a proxy to see its real speed.
- **Per-domain routing** - send only chosen domains (and their subdomains) through the VPN; everything else goes direct.
- **VPN over VPN** - route one proxy's tunnel through another proxy, so the second VPN server only sees the first one's IP.
- **Backup** - save every proxy to one password-protected file and restore it on another computer.
- **Safe logs** - keys and passwords are hidden in the log, so it can be shared when asking for help.
- **Keyboard** - Ctrl+F search, Ctrl+N add, Ctrl+A select all, Delete removes the selection, Esc clears it.
- **Updates itself** - checks GitHub for a new version, downloads the installer and verifies its SHA-256 before running it.

## Where data is stored

| What | Where |
|---|---|
| Proxy list and settings (Windows) | `%APPDATA%\com.vpnproxy.manager\data.json` |
| Proxy list and settings (macOS) | `~/Library/Application Support/com.vpnproxy.manager/data.json` |

WireGuard configs (including the private key) and proxy passwords are encrypted. On Windows they use DPAPI, so only your Windows account on this machine can read them. On macOS they use AES-256-GCM with a key kept in your Keychain.

## Troubleshooting

| Problem | What to do |
|---|---|
| Status stays at **Connecting** then turns to **Connection lost** | The VPN server did not answer. Check that the config is still valid in your provider's account page, and that the plan's connection limit is not exceeded. |
| Proton free: some proxies of an account never connect | Proton's free plan only accepts the configs used most recently on an account for a while. Keep the group limit at 1 and use the proxies one at a time. |
| **Port ... is used by another program** | Another program holds that port. Open **Edit** from the row menu and choose a different port. |
| A Cloudflare WARP proxy shows **Connection lost** right after reopening the app | Cloudflare ignores the first handshakes for a short while after the app was closed abruptly. The app retries by itself and usually reconnects within 2 to 3 minutes. If it still fails, open the row menu and choose **Re-register WARP device**. |
| An app does not go through the proxy | The app must have a proxy setting. Apps without one need a tool such as Proxifier. |
| macOS: "VPN Proxy Manager can't be opened" or "is damaged" | The app is not notarized by Apple yet. Follow step 4 of the macOS install above (Open Anyway, or the `xattr` command). |
| Games or voice calls do not work through the proxy | UDP only goes through the SOCKS5 port, and the app must support SOCKS5 UDP. The HTTP port carries TCP only. |

## Author

Made by **duckmartians**.

- Homepage: [duckspace.net](https://duckspace.net)
- YouTube: [@duckmartians](https://www.youtube.com/@duckmartians)
- Telegram: [join the group](https://t.me/+eXFkN4vi1Tg3Zjg9)

## Credits

The tunnel runs on [awg-wireproxy](https://github.com/bropines/awg-wireproxy) (ISC License), a fork of [wireproxy](https://github.com/windtf/wireproxy) (ISC License) with AmneziaWG support, bundled with the app.
