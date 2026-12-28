<h1 align="center">VPN Proxy Manager: Turn WireGuard VPN configs into SOCKS5 and HTTP proxies</h1>

<p align="center"><b>Turn WireGuard VPN configs into local SOCKS5 and HTTP proxies. Run many at once, each on its own port with its own exit IP, without touching the rest of your network.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-setup.exe"><img alt="VPN Proxy Manager: Download Windows" src="https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://apps.microsoft.com/detail/XPDL3R9QLRCS3Z"><img alt="VPN Proxy Manager: Download Microsoft Store" src="https://img.shields.io/badge/Download-Microsoft%20Store-0067B8?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-mac-arm64.dmg"><img alt="VPN Proxy Manager: Download Mac Apple Silicon" src="https://img.shields.io/badge/Download-Mac%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-mac-intel.dmg"><img alt="VPN Proxy Manager: Download Mac Intel" src="https://img.shields.io/badge/Download-Mac%20Intel-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/en/vpn-proxy-manager/"><img alt="Website" src="https://img.shields.io/badge/Website-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/vpn-proxy-manager/"><img alt="VPN Proxy Manager - Turn WireGuard VPN configs into SOCKS5 and HTTP proxies" src="docs/screenshots/en/cover.webp" width="860"></a></p>

Free Windows and macOS app that turns WireGuard .conf files (Proton VPN, Mullvad, Surfshark, Cloudflare WARP…) into local SOCKS5 and HTTP proxies. Run many at once, each with its own exit IP, without changing your whole network.

**Full guide, screenshots and videos: [duckspace.net/en/vpn-proxy-manager](https://duckspace.net/en/vpn-proxy-manager/)**

---

## Get started

### Install

#### Windows

1. Download **[VPN-Proxy-Manager-setup.exe](https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-setup.exe)** (Windows 10 or 11, 64-bit). The installer is signed by **DUCKMARTIANS**. Or install it from the **[Microsoft Store](https://apps.microsoft.com/detail/XPDL3R9QLRCS3Z)**.
2. Run it. It installs for your Windows account only, no administrator rights needed.
3. The app opens in English. Pick your language and light or dark look in **Settings**.

#### macOS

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

#### Updates

The app checks GitHub for new versions and updates itself. On Windows it runs the new installer; on a Mac it opens the new `.dmg` so you can drag the new version into Applications (replace the old one).

### First steps

1. **Get .conf files** - Download WireGuard configs from your VPN provider's account page, one file per server. No VPN yet? Create a free **Cloudflare WARP** proxy right in the app.
2. **Add proxies** - Pick or drop many files (zip files too) onto the window and give each VPN account its own **group**.
3. **Switch on and paste** - Flip the switch, wait for the exit IP, click the SOCKS5 or HTTP port to copy it and paste it into the app that should use the VPN.

[Watch the video tutorial](https://www.youtube.com/watch?v=9lguYXSrvCM)

---

## Features

Version 1.0.

### Many proxies side by side

Every config gets its own SOCKS5 and HTTP port, assigned automatically. Each row shows the exit IP, country, latency and traffic speed; stopped proxies keep their last latency and exit IP (in grey) so you can compare before picking one. Only apps pointed at a proxy go through the VPN; everything else on your computer keeps its normal connection.

<img alt="VPN Proxy Manager: Many proxies side by side" src="docs/screenshots/en/main.webp" width="760">

### Groups, limits and rotation

Put the proxies of one VPN account in a group with its own color and a limit on how many run at once. With rotation on, starting a proxy in a full group stops the one that has run the longest. For limited groups, **Start all** goes one proxy at a time, measures the real latency and keeps the fastest; different groups run in parallel.

<img alt="VPN Proxy Manager: Groups, limits and rotation" src="docs/screenshots/en/groups.webp" width="760">

### Works with many providers

Any provider that exports a standard WireGuard `.conf` file works: Proton VPN (free plan included), Mullvad, Surfshark, Windscribe, IVPN, AirVPN, AmneziaWG and self-hosted servers. Cloudflare WARP takes one click and no account.

<img alt="VPN Proxy Manager: Works with many providers" src="docs/screenshots/en/providers.webp" width="760">

### Runs in the background, recovers itself

Starts with your computer (Windows or macOS) and runs from the tray / menu bar, restarts the proxies that were running last time, and restarts any proxy that loses its connection. Optional proxy username and password, sharing with other computers on your LAN, and a password-protected backup of every proxy.

<img alt="VPN Proxy Manager: Runs in the background, recovers itself" src="docs/screenshots/en/settings.webp" width="760">

### Light, dark and 10 languages

Light or dark theme following the system; the window opens at a size that fits your screen, on the screen you used last. In English, Vietnamese, Simplified Chinese, Japanese, Korean, Spanish, Portuguese (Brazil), Russian, French and Indonesian.

<img alt="VPN Proxy Manager: Light, dark and 10 languages" src="docs/screenshots/en/light.webp" width="760">

---

## Free

No account, no license key, no locked features. Use your own VPN plan, or Cloudflare WARP and the Proton VPN free plan.

- Unlimited proxies
- Six proxy string formats to copy or export
- Pick which domains use the VPN, chain 2 VPNs
- Real speed test through the proxy
- The app checks for and installs new versions from GitHub

---

## Requirements and details

| | |
|---|---|
| **Operating system** | Windows 10 / 11 64-bit (x64) · macOS 11 Big Sur or later, Apple Silicon or Intel |
| **Bundled** | The [awg-wireproxy](https://github.com/bropines/awg-wireproxy) tunnel (open source, ISC license) - no WireGuard install needed |
| **Proxy ports** | SOCKS5 (TCP + UDP) and HTTP (TCP), this computer only (127.0.0.1) by default |
| **Folders** | Windows: the app installs to `%LOCALAPPDATA%\VPN Proxy Manager`, data in `%APPDATA%\com.vpnproxy.manager\data.json` · macOS: data in `~/Library/Application Support/com.vpnproxy.manager`, the encryption key in your Keychain |
| **Languages** | English, Tiếng Việt, 简体中文, 日本語, 한국어, Español, Português (Brasil), Русский, Français, Bahasa Indonesia |
| **Install on a Mac** | Open the .dmg and drag the app into **Applications**. The app is not notarized by Apple yet: the first time, go to *System Settings > Privacy &amp; Security* and click **Open Anyway** (macOS 15+), or right-click the app > **Open** (macOS 14 or earlier). If it says the app "is damaged", run `xattr -dr com.apple.quarantine "/Applications/VPN Proxy Manager.app"`. Details in the [README](https://github.com/duckmartians/VPN-Proxy-Manager#macos). |
| **Version** | [See the latest release on GitHub](https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest) · the app updates itself |

---

## Supported VPN providers

Any provider that exports a standard WireGuard `.conf` file works. The **?** button in the add dialog lists them with a link to each account page.

| Provider | Notes |
|---|---|
| Proton VPN | Tested. The free plan can create many configs but runs one connection at a time: put them in one group with a limit of 1. |
| Mullvad, Surfshark, Windscribe, IVPN, AirVPN | Standard WireGuard configs. |
| Cloudflare WARP | Tested. Free, no account: the app creates WARP proxies itself in one click. The exit IP stays in your own country, and WARP proxies usually share the same exit IP. |
| AmneziaWG (AmneziaVPN) | WireGuard with obfuscation, for networks that block plain WireGuard. |
| Self-hosted WireGuard | Any client `.conf`. |

---

## Where your data lives

| What | Where |
|---|---|
| Proxy list and settings (Windows) | `%APPDATA%\com.vpnproxy.manager\data.json` |
| Proxy list and settings (macOS) | `~/Library/Application Support/com.vpnproxy.manager/data.json` |

WireGuard configs (including the private key) and proxy passwords are encrypted. On Windows they use DPAPI, so only your Windows account on this machine can read them. On macOS they use AES-256-GCM with a key kept in your Keychain.

---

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

---

## FAQ

**Is it really free?**<br>
Yes. The app is free, with no paid plan and no account. You only need your own VPN configs, or Cloudflare WARP / the Proton VPN free plan.

**How is this different from a normal VPN app?**<br>
A normal VPN app moves your whole computer onto one server. Here every config becomes its own proxy: only apps pointed at a proxy use the VPN, and many proxies run at once with different exit IPs.

**How do I use the Proton VPN free plan?**<br>
Create several WireGuard configs in your Proton account and add them to one group with a limit of 1. The free plan runs one connection at a time; **Start all** tries them one by one and keeps the fastest server.

**Do games or voice calls go through the proxy?**<br>
UDP only goes through the SOCKS5 port, and the app must support SOCKS5 UDP. The HTTP port carries TCP only. Apps without a proxy setting need a tool such as Proxifier.

**Are my VPN keys safe?**<br>
WireGuard configs (including private keys) and proxy passwords are encrypted: DPAPI on Windows, AES-256-GCM with a key in your Keychain on macOS. Only your account on this computer can read them. Logs hide keys and passwords. The app only connects to your VPN servers, an exit-IP lookup service and GitHub (update checks). See our [Privacy Policy](https://duckspace.net/privacy.html#en).

**Is there a macOS version?**<br>
Yes, for Apple Silicon (M1 or later) and Intel Macs on macOS 11 or later. Download the file for your chip, open the .dmg and drag the app into Applications; the first time, allow it in Privacy &amp; Security, since the app is not notarized by Apple yet.

---

## Documentation

- [Detailed guide](docs/GUIDE.md): every page, option and tip

---

## Credits

The tunnel runs on [awg-wireproxy](https://github.com/bropines/awg-wireproxy) (ISC License), a fork of [wireproxy](https://github.com/windtf/wireproxy) (ISC License) with AmneziaWG support, bundled with the app.

---

## More tools

- [Mouse Synchronization](https://duckspace.net/en/mouse-sync/)
- [Cookie Exporter](https://duckspace.net/en/cookie-exporter/)
- [G-Labs Video Downloader](https://duckspace.net/en/video-downloader/)
- [See every app](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>Use VPNs and proxies in line with your VPN provider's terms and the law where you live. Proton VPN, Mullvad, Surfshark, Windscribe, IVPN, AirVPN, Cloudflare WARP, AmneziaVPN and WireGuard are trademarks of their respective owners; the app is not affiliated with or endorsed by them.</sub>
