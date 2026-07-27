# kn-vpn-installer

One-command VPN server installer for a fresh Ubuntu VPS: **VLESS + XHTTP + Reality** on port 443, managed through the [3X-UI](https://github.com/MHSanaei/3x-ui) panel. From a bare server to a working VPN in **3–4 minutes**, with a minimum of questions.

Tested on **Ubuntu 22.04** and **Ubuntu 24.04** — works out of the box, no manual changes needed after install.

![3X-UI panel after installation](screenshots/panel.png)

## What it does

- Installs the latest **3X-UI** release (amd64 / arm64) as a systemd service.
- Creates a **VLESS + XHTTP + Reality** inbound on **443/TCP** — traffic looks like ordinary TLS to a real, verified donor site (TLS 1.3 + HTTP/2 probe before locking it in).
- Hardens the panel: **random port, random URL path, random credentials, self-signed TLS**. The panel is unreachable unless you know the exact URL.
- Enables **BBR** congestion control for better throughput.
- Prints ready-to-import `vless://` links and saves everything (credentials, links, install map, log) to `/home/kn-vpn-installer/`.
- **Safe re-run**: if an existing install is detected, you choose between a clean reinstall or just adding one more client — nothing is overwritten silently.

## Requirements

- Ubuntu 22.04 or 24.04 VPS (fresh server recommended)
- Root access (`sudo`)
- x86_64 or arm64 CPU, ≥ 500 MB free disk
- Port **443** free (the script detects and refuses to touch a foreign service on 443)

## Usage

Copy the script to the server and run it as root:

```bash
scp kn-vpn-installer.sh root@YOUR_SERVER_IP:
ssh root@YOUR_SERVER_IP
sudo bash kn-vpn-installer.sh
```

Or download it directly on the server:

```bash
curl -fsSLO https://raw.githubusercontent.com/kefir-100/kn-vpn-installer/master/kn-vpn-installer.sh
sudo bash kn-vpn-installer.sh
```

### Questions you will be asked

Every question has a sensible default — pressing **Enter** all the way through gives a working setup.

1. **Existing install detected?** (only on re-run) — `1` reinstall from scratch, `2` add a new client, anything else cancels.
2. **Public IP** — auto-detected; confirm with Enter or type another IPv4.
3. **Reality SNI donor** — use the verified default (`github.com`) or enter your own domain (it is probed for TLS 1.3 + h2 before being accepted).
4. **Inbound name** — label shown in 3X-UI (default `vpn-vless-xhttp-reality`).
5. **Client name** — label for the first key (default `vpn`).
6. **Subscription ID** — a random unique subId is generated; keep it or type your own (≥ 16 chars).
7. **Proceed? [y/N]** — final summary confirmation before anything is installed.
8. **Panel credentials** — a random username/password is generated; keep them or enter your own.

### Optional flags

```bash
sudo bash kn-vpn-installer.sh [--keys N] [--sni DOMAIN] [--client NAME] [--inbound NAME] [--dry-run]
```

Environment overrides: `GOVPN_KEYS`, `GOVPN_SNI`, `GOVPN_CLIENT`, `GOVPN_INBOUND`, `GOVPN_DRYRUN=1`.

## After installation

Everything the script produced lives in one place — `/home/kn-vpn-installer/`:

| File | Purpose |
| --- | --- |
| `panel-credentials.txt` | Panel URL + username / password |
| `clients.txt` | Client names + their `vless://` links |
| `INSTALL-INFO.txt` | Map of every path the installer touched |
| `state.env` | Machine-readable install parameters |
| `vpn-installer.log` | Full installer log |

To add another client later, just re-run `sudo bash kn-vpn-installer.sh` and pick **"Add a new client"** — the existing setup is untouched.

## Recommended clients

Copy the `vless://` link printed at the end of the install (or from `/home/kn-vpn-installer/clients.txt`) and import it from the clipboard:

| Platform | Client | Download |
| --- | --- | --- |
| Windows | **v2rayN** (`v2rayN-windows-64-desktop.zip`) | [github.com/2dust/v2rayN — Releases](https://github.com/2dust/v2rayN/releases) |
| Android | **v2rayNG** | [github.com/2dust/v2rayNG — Releases](https://github.com/2dust/v2rayNG/releases) |
| iOS | **v2RayTun** | [App Store](https://apps.apple.com/app/v2raytun/id6476628951) |

## License

[MIT](LICENSE) — free to use, modify, and share.

## Author

**Kir Nikki** — [github.com/kefir-100](https://github.com/kefir-100)
