<h1 align="center">VPN Proxy Manager</h1>

<p align="center"><b>A Windows app that turns WireGuard VPN configs into local SOCKS5 and HTTP proxies. Run many at once, each on its own port with its own exit IP, without changing the network of the whole machine.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center"><b>Work in progress. There is no download yet.</b></p>

<p align="center">
  Made by <b>duckmartians</b> ·
  <a href="https://duckspace.net">duckspace.net</a> ·
  <a href="https://www.youtube.com/@duckmartians">YouTube</a> ·
  <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a>
</p>

<p align="center"><img src="docs/screenshots/main.webp" alt="VPN Proxy Manager main window" width="900"></p>

---

## Status

The app is still being built and has not been released. There is no installer to download yet. This page will get a download link when the first version is ready.

What follows describes how the app works in its current state.

## First run

1. No VPN yet? Click **Create free Cloudflare WARP proxies** and skip step 2. Otherwise, in your VPN provider's account page, create a **WireGuard configuration** and download the `.conf` file, one file per server.
2. In the app, click **Add proxy**, pick one or many `.conf` files (or drag them in, or paste the text).
3. Flip the switch on a row. When the status turns to **Đang chạy**, the exit IP and country appear.
4. Click a port chip (**SOCKS5** or **HTTP**) to copy the proxy address, then paste it into the proxy setting of the app you want to route through the VPN.

Only apps that you point at the proxy go through the VPN. Everything else on the machine keeps its normal connection.

## Supported VPN providers

Any provider that exports a standard WireGuard `.conf` file works. The **?** button in the add dialog lists them with a link to each account page.

| Provider | Notes |
|---|---|
| Proton VPN | Tested. Free plan can create configs, one connection at a time. |
| Mullvad, Surfshark, Windscribe, IVPN, AirVPN | Standard WireGuard configs. |
| Cloudflare WARP | Tested. Free, no account: the app creates WARP proxies itself in one click. Exit IP stays in your own country, and WARP proxies usually share the same exit IP. |
| AmneziaWG (AmneziaVPN) | WireGuard with obfuscation, for networks that block plain WireGuard. |
| Self-hosted WireGuard | Any client `.conf`. |

## Features

- **Many proxies in parallel** - each config gets its own SOCKS5 and HTTP port, assigned automatically. SOCKS5 carries UDP too.
- **Free Cloudflare WARP in one click** - no VPN subscription needed to get started.
- **AmneziaWG** - obfuscated WireGuard configs work alongside normal ones.
- **Bulk add** - select or drop many files (or .zip archives) anywhere on the window, or paste several configs at once, with a shared VPN account label and proxy login. Optionally start them right away.
- **Bulk actions** - tick several rows to start, stop, assign an account, set a login, copy or delete them together. Shift-click selects a range.
- **Duplicate guard** - a config whose WireGuard key is already used by another proxy is refused, since two proxies on one key fight over the connection.
- **Replace config** - swap in a new `.conf` for a proxy while keeping its name, ports and login.
- **Live status** - exit IP, country, latency, live traffic speed and last handshake for each proxy. Check all selected proxies at once.
- **Self-healing** - a proxy that loses its connection or whose process dies is restarted automatically.
- **Copy and export** - six proxy string formats, copy one, copy all, or export to a text file.
- **Proxy login** - optional username and password per proxy, and an option to share proxies with other machines on the LAN.
- **Filters and sorting** - by status and by VPN account, sort by name, status, exit IP or latency. A warning appears when one account runs more connections than its plan allows (limit per account or shared).
- **LAN safety** - when proxies are shared on the LAN, any proxy without a password is flagged with a one-click fix.
- **Stays out of the way** - can start with Windows straight into the tray, minimises to the tray and brings back the proxies that were running last time.
- **10 languages** - Vietnamese, English, Simplified Chinese, Japanese, Korean, Spanish, Portuguese (Brazil), Russian, French and Indonesian. Opens in English the first time; your choice in Settings is saved.
- **Speed test** - download 10 MB through a proxy to see its real speed.
- **Per-domain routing** - send only chosen domains (and their subdomains) through the VPN; everything else goes direct.
- **VPN over VPN** - route one proxy's tunnel through another proxy, so the second VPN server only sees the first one's IP.
- **Local API** - automation tools can list proxies and start or stop them over `http://127.0.0.1` with an access token.
- **Backup** - save every proxy to one password-protected file and restore it on another computer.
- **Safe logs** - keys and passwords are hidden in the log, so it can be shared when asking for help.
- **Keyboard** - Ctrl+F search, Ctrl+N add, Ctrl+A select all, Delete removes the selection, Esc clears it.
- **Updates itself** - checks GitHub for a new version, downloads the installer and verifies its SHA-256 before running it.

## Local API

Turn it on in **Settings**, then send the access token shown there as `Authorization: Bearer <token>` (or `?token=<token>`). The API listens on `127.0.0.1` only and refuses requests coming from web pages.

| Request | Result |
|---|---|
| `GET /api/proxies` | All proxies as JSON, with ready-made `socks5` and `http` strings |
| `GET /api/proxies.txt?format=socks-url` | Running proxies, one per line. Formats: `socks-url`, `http-url`, `socks-plain`, `http-plain`, `socks-colon`, `http-colon`. Add `&status=all` to include stopped ones |
| `POST /api/proxies/<id>/start` | Start a proxy |
| `POST /api/proxies/<id>/stop` | Stop a proxy |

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
| A Cloudflare WARP proxy shows **Mất kết nối** right after reopening the app | Cloudflare ignores the first handshakes for a short while after the app was closed abruptly. The app retries by itself and usually reconnects within 2 to 3 minutes. If it still fails, open the row menu and choose **Re-register WARP device**. |
| An app does not go through the proxy | The app must have a proxy setting. Apps without one need a tool such as Proxifier. |
| Games or voice calls do not work through the proxy | UDP only goes through the SOCKS5 port, and the app must support SOCKS5 UDP. The HTTP port carries TCP only. |

## Author

Made by **duckmartians**.

- Homepage: [duckspace.net](https://duckspace.net)
- YouTube: [@duckmartians](https://www.youtube.com/@duckmartians)
- Telegram: [join the group](https://t.me/+eXFkN4vi1Tg3Zjg9)

## Credits

The tunnel runs on [awg-wireproxy](https://github.com/bropines/awg-wireproxy) (ISC License), a fork of [wireproxy](https://github.com/windtf/wireproxy) (ISC License) with AmneziaWG support, bundled with the app.
