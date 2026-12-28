# VPN Proxy Manager: detailed guide

[Back to the README](../README.md) · [duckspace.net/en/vpn-proxy-manager](https://duckspace.net/en/vpn-proxy-manager/)

---

## First run

1. No VPN yet? Open the arrow next to **Add proxy** and choose **Create free Cloudflare WARP proxies**, then skip step 2. Otherwise, in your VPN provider's account page, create a **WireGuard configuration** and download the `.conf` file, one file per server.
2. Click **Add proxy** and pick one or many `.conf` files (or drag them anywhere onto the window, or paste the text). Give them a **group**, usually one group per VPN account.
3. Flip the switch on a row. When the status turns to **Running**, the exit IP and country appear.
4. Click a port chip (**SOCKS5** or **HTTP**) to copy the proxy address, then paste it into the proxy setting of the app you want to route through the VPN.

Only apps that you point at the proxy go through the VPN. Everything else on the machine keeps its normal connection.

---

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

---

## Screens

<img alt="Adding .conf files" src="screenshots/en/add.webp" width="760">

<img alt="Menu of one proxy" src="screenshots/en/menu.webp" width="760">
