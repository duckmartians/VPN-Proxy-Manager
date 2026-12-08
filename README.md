<h1 align="center">VPN Proxy Manager</h1>

<p align="center"><b>A Windows app that turns WireGuard VPN configs into local SOCKS5 and HTTP proxies. Run many at once, each on its own port with its own exit IP, without changing the network of the whole machine.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-setup.exe"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white"></a>
</p>

<p align="center"><img src="docs/screenshots/main.webp" alt="VPN Proxy Manager main window" width="900"></p>

---

## Install

### Step 1 - Download

| Your machine | Download | Notes |
|---|---|---|
| Windows 10 / 11 (64-bit) | [`VPN-Proxy-Manager-setup.exe`](https://github.com/duckmartians/VPN-Proxy-Manager/releases/latest/download/VPN-Proxy-Manager-setup.exe) | Installer |

Nothing else to install. The app uses the WebView2 runtime that ships with Windows 10 and 11.

### Step 2 - Install

1. Open the downloaded **`VPN-Proxy-Manager-setup.exe`**.
2. If **"Windows protected your PC"** (SmartScreen) appears, click **More info** then **Run anyway**.
3. Let the installer finish, then launch **VPN Proxy Manager** from the **Start Menu**.

No administrator rights and no virtual network adapter are needed.

## First run

1. In your VPN provider's account page, create a **WireGuard configuration** and download the `.conf` file. One file per server.
2. In the app, click **Thêm proxy**, pick one or many `.conf` files (or drag them in, or paste the text).
3. Flip the switch on a row. When the status turns to **Đang chạy**, the exit IP and country appear.
4. Click a port chip (**SOCKS5** or **HTTP**) to copy the proxy address, then paste it into the proxy setting of the app you want to route through the VPN.

Only apps that you point at the proxy go through the VPN. Everything else on the machine keeps its normal connection.

## Supported VPN providers

Any provider that exports a standard WireGuard `.conf` file works. The **?** button in the add dialog lists them with a link to each account page.

| Provider | Notes |
|---|---|
| Proton VPN | Tested. Free plan can create configs, one connection at a time. |
| Mullvad, Surfshark, Windscribe, IVPN, AirVPN | Standard WireGuard configs. |
| Cloudflare WARP | Through the `wgcf` tool. |
| Self-hosted WireGuard | Any client `.conf`. |

Not supported: OpenVPN (`.ovpn`) files, NordVPN and ExpressVPN (no WireGuard export), AmneziaWG.

## Features

- **Many proxies in parallel** - each config gets its own SOCKS5 and HTTP port, assigned automatically.
- **Bulk add** - select or drop many files, or paste several configs at once, with a shared VPN account label and proxy login.
- **Live status** - exit IP, country and latency for each proxy, checked on a schedule.
- **Self-healing** - a proxy that loses its connection or whose process dies is restarted automatically.
- **Copy and export** - six proxy string formats, copy one, copy all, or export to a text file.
- **Proxy login** - optional username and password per proxy, and an option to share proxies with other machines on the LAN.
- **Filters** - by status and by VPN account, with a warning when one account runs more connections than its plan allows.
- **Stays out of the way** - minimises to the system tray and brings back the proxies that were running last time.
- **Updates itself** - checks GitHub for a new version, downloads the installer and verifies its SHA-256 before running it.

## Where data is stored

| What | Where |
|---|---|
| Proxy list and settings | `%APPDATA%\com.vpnproxy.manager\data.json` |

WireGuard configs (including the private key) and proxy passwords are encrypted with Windows DPAPI, so the file can only be read by your Windows account on this machine.

## Troubleshooting

| Problem | What to do |
|---|---|
| Status stays at **Đang kết nối** then turns to **Mất kết nối** | The VPN server did not answer. Check that the config is still valid in your provider's account page, or that the plan's connection limit is not exceeded. |
| **Cổng ... đang bị chương trình khác dùng** | Another program holds that port. Open **Sửa** from the row menu and choose a different port. |
| An app does not go through the proxy | The app must have a proxy setting. Apps without one need a tool such as Proxifier. |
| Games or voice calls do not work through the proxy | The proxy carries TCP only. |

## Credits

The WireGuard tunnel runs on [wireproxy](https://github.com/pufferffish/wireproxy) (ISC License), bundled with the app.
