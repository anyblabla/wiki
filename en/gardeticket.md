---
title: GardeTicket - Keep your receipts and warranties on your phone
description: >-
  GardeTicket: free and private app to keep your receipts and track your
  warranties. Photo or PDF, alerts before expiration, works offline. Everything
  stays on your phone. Code on GitHub and Gitea, Debian + nginx deployment.
published: true
date: '2026-12-20T22:29:14.417Z'
tags:
  - gardeticket
  - pwa
  - warranty
  - receipts
  - privacy
  - open source
  - self hosting
  - nginx
  - debian
  - debian 13
  - nginx proxy manager
editor: markdown
dateCreated: '2026-11-24T22:46:31.339Z'
---

**GardeTicket** is a web application (PWA) for keeping your warranties and grocery receipts. Everything is stored **only in your phone's browser**: no data is ever sent to a server.

👉 **Use the app: [gardeticket.blablalinux.be](https://gardeticket.blablalinux.be)** (open from a smartphone or tablet)

![GardeTicket Warranties view preview](gardeticket/apercu.png =33%x) ![GardeTicket Groceries and monthly budget preview](gardeticket/apercu-02.jpg =29%x) ![GardeTicket statistics preview](gardeticket/apercu-03.png =33%x)

## What GardeTicket Does

- 🗂️ Separate your purchases into two distinct spaces: **🛡️ Warranties** (covered devices and invoices, organized by category) and **🛒 Groceries** (supermarket receipts with automatic monthly budget calculation and cleanup of receipts older than 3 months)
- 💼 **Business receipts**: check the *Business receipt (pro expense)* option in the form (warranties or groceries) to display a *💼 Pro* badge, automatically enable the **All / Personal / Pro** filter, show the pro subtotal in stats, and include a *Pro* column (*Yes* / *No*) in CSV exports
- 📑 **Multi-page receipts**: attach up to 6 photos or PDF invoices to a single purchase (independent crop and rotation per page, fullscreen navigation, and grouped sharing)
- 📷 Photograph a receipt (auto-crop and black-and-white "scanner" filter enabled by default for crisp, lightweight scans) or import a PDF invoice
- 📄 **Warranty claim PDF export** (`📄 PDF Dossier`): generate an A4 summary document 100% locally in the colors of your active theme, including warranty details, serial number, and all attached proof of purchase
- 📅 Calculate warranty expiration (1, 2, 3, 5 years, or lifetime) with color indicators: green, orange (less than 3 months left), gray (expired)
- 🔔 Display an alert banner before expiration and create a calendar reminder (`.ics` file) with a customizable lead time (**15, 30, or 60 days** before expiration, saved locally)
- 🔍 Find any purchase by combining search (item, store, category, or serial number), warranty status, category filter, and the **Personal / Pro** filter
- 📊 View detailed purchase statistics (dedicated Warranties and Groceries tabs: total amount tracked, pro subtotal, value still under warranty, monthly average, average basket, largest receipt, breakdown by year, category, and store) and export them to **CSV** (compatible with Excel and LibreOffice Calc)
- 📤 Share all photos or PDF invoices of a receipt in one go with customer support
- 💾 Track unsaved changes (counter and gentle reminder), export your receipts locally (`.json`), send them to your cloud (`.txt`), and restore them without duplicates
- ☰ **Streamlined mobile interface**: compact header with direct access to **📊 Stats** and a **☰ Menu** dropdown containing the user guide, themes, release notes, and upcoming features
- 🎨 Choose from 8 color themes (the palette closes automatically after selection), with automatic light or dark mode
- 📴 Work even without an internet connection

## Install the App on Your Phone

GardeTicket opens in your browser, but you can install it like a native app:

- **Android** (Chrome, Vivaldi, Brave…): menu (three dots) → *Add to Home screen* or *Install app*
- **iPhone** (Safari): *Share* button → *Add to Home Screen*

> ℹ️ The app is designed for smartphones and tablets: access from desktop computers is intentionally blocked.

## Privacy and Backups

Your receipts stay inside your phone's browser. If you clear browser data, uninstall the browser, or switch phones, **they will be deleted**.

Remember to regularly use the **💾 Backup** (or **🌐 To cloud**) button and keep the resulting file somewhere safe. The **📂 Restore** button lets you recover everything (`.json` or `.txt` files) without duplicates.

## Self-Host GardeTicket

The app is a simple static site (HTML, CSS, JavaScript) with no database or dependencies. You can host it yourself to stay in control of your instance.

**What you need:**

- a server (a VM, an LXC container, or a Raspberry Pi is plenty);
- a **dedicated domain or subdomain**: the app must be served from the root (`/`);
- **HTTPS**, required to install the app on your phone, use offline mode, and access the camera.

**Which option should you choose?**

| Option | Best for |
| --- | --- |
| **1. Docker Compose** | Recommended if you already self-host your services with Docker |
| **2. Script behind a reverse proxy** | Debian 13 server with Nginx Proxy Manager (or similar) handling HTTPS |
| **3. Standalone script** | Debian 13 server managing HTTPS itself with Let's Encrypt |

### Option 1: Docker Compose (recommended)

The multi-architecture image (`linux/amd64` and `linux/arm64`) is published automatically on GitHub Container Registry (`ghcr.io/anyblabla/gardeticket:latest`) and on my Gitea (`gitea.blablalinux.be/blablalinux/gardeticket:latest`). A **`:dev`** test image is also built on every push to the `dev` branch.

```bash
mkdir -p gardeticket && cd gardeticket
cat << 'YAML' > docker-compose.yml
services:
  gardeticket:
    image: ghcr.io/anyblabla/gardeticket:latest
    container_name: gardeticket
    restart: unless-stopped
    ports:
      - "8080:80"
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- [http://127.0.0.1/](http://127.0.0.1/) > /dev/null || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
YAML
docker compose up -d
```

> ℹ️ Even when hosted with Docker, the app remains **100% client-side**: no volume is needed (adding one would actually block automatic image updates), and receipts remain stored inside each phone's browser.

<details>
<summary>Customize the app files with Docker (advanced)</summary>

If you want to edit the HTML/CSS/JS code yourself while using Docker, first extract the web folder from the container before mounting it as a volume (automatic UI updates will no longer apply):

```bash
docker cp gardeticket:/var/www/gardeticket ./www
```

Then add the volume to `docker-compose.yml` and restart the container:

```yaml
    volumes:
      - ./www:/var/www/gardeticket:ro
```

</details>

The app then responds over HTTP on port `8080` of your server. Place the container behind a reverse proxy with **HTTPS** (see [Nginx Proxy Manager Settings](#nginx-proxy-manager-settings)).

### Option 2: Installation Script Behind a Reverse Proxy (Debian 13)

The repository includes a script that installs nginx and deploys the files to `/var/www/gardeticket`:

```bash
sudo apt-get install -y git
git clone [https://github.com/anyblabla/gardeticket.git](https://github.com/anyblabla/gardeticket.git)
cd gardeticket
sudo bash deploy/install.sh
```

The server then serves the app over HTTP on port `80` with a minimal vhost. All that's left is to configure your reverse proxy (see [Nginx Proxy Manager Settings](#nginx-proxy-manager-settings)).

### Option 3: Standalone Installation Script (HTTPS with Let's Encrypt)

```bash
sudo bash deploy/install.sh --standalone --domain tickets.example.com --email you@example.com
```

The nginx vhost then handles the security headers, CSP, desktop blocking, and Let's Encrypt certificate directly.

<details>
<summary>Options for the <code>install.sh</code> script</summary>

| Option | Effect |
| --- | --- |
| `--domain NAME` | domain name for the vhost (default: default site) |
| `--standalone` | standalone vhost (headers, CSP, desktop blocking) |
| `--email ADDRESS` | Let's Encrypt HTTPS (implies `--standalone`, requires `--domain`) |
| `--web-root PATH` | web root directory (default `/var/www/gardeticket`) |
| `--allow-desktop` | with `--standalone`: do not block desktop browsers |
| `--update` | redeploy only the app files without modifying nginx |
| `--force-nginx` | regenerate the vhost even if it already exists |
| `--uninstall` | remove the site (nginx stays installed) |

The script is safe to re-run: an existing vhost is not overwritten (unless `--force-nginx` is used), and the previous site contents are kept in `/var/backups/gardeticket/previous`.

</details>

### Nginx Proxy Manager Settings

For options 1 and 2, use the following host settings in NPM:

- **Details**: `http`, server IP, port `8080` (Docker) or `80` (script);
- **SSL**: certificate, *Force SSL*, *HTTP/2*, *HSTS*;
- **Custom Nginx Configuration**: paste the contents of [`deploy/npm-advanced-config.conf`](https://github.com/anyblabla/gardeticket/blob/main/deploy/npm-advanced-config.conf) (security headers, CSP, desktop blocking);
- **"Mobile only" 403 page**: copy [`deploy/403_gardeticket/index.html`](https://github.com/anyblabla/gardeticket/blob/main/deploy/403_gardeticket/index.html) into NPM's `data/403_gardeticket/` folder (visible inside the container as `/data/403_gardeticket/`). This is what desktop visitors will see;
- **Custom Locations**: add `/sw.js` (forwarding to `http://<SERVER_IP>:<PORT>`) with `Cache-Control "no-cache, no-store, must-revalidate"` and `X-Content-Type-Options "nosniff"`, to prevent an old service worker from staying cached.

## Updating

**With Docker Compose:**

```bash
docker compose pull && docker compose up -d
```

Also compatible with Watchtower for automatic updates.

**With the installation script:**

```bash
cd gardeticket
git pull
sudo bash deploy/install.sh --update
```

> ⚠️ The service worker caches files for offline use. If you modify the files in `app/` yourself, increment `CACHE_NAME` in `app/sw.js` (for example `gardeticket-v39`), otherwise phones will keep the old version.

## Important Notes

- **HTTPS required**: without it, the service worker and home screen installation will not work.
- **Host at the root of a domain or subdomain**: `manifest.json` and `sw.js` use absolute paths (`/`, `/icon-192.png`…).
- **Strict CSP** (`script-src 'self'`): no inline JavaScript in pages, which is why `theme-init.js` exists. No `onclick="…"` either.
- **Mobile only**: desktop blocking relies on the User-Agent header, so it can be bypassed. An `Uptime-Kuma` exception lets monitoring through.

## Troubleshooting

- **The "Install app" button doesn't appear, or the camera doesn't work**: make sure the site is served over **HTTPS**.
- **The old version still appears after an update**: check the custom `/sw.js` location (no cache) and, if you modified the files, the `CACHE_NAME` value in `app/sw.js`.
- **An "access denied" page shows up on desktop**: that's the intentional desktop block. In standalone mode, you can disable it with `--allow-desktop`.
- **My receipts disappeared**: they are stored in the browser, so they are wiped if browser data is cleared. Use **📂 Restore** with your latest backup.

## Source Code

The source code is open source and mirrored on two identical repositories:

- 🐙 **GitHub**: [github.com/anyblabla/gardeticket](https://github.com/anyblabla/gardeticket)
- 🍵 **Gitea** (my instance): [gitea.blablalinux.be/blablalinux/gardeticket](https://gitea.blablalinux.be/blablalinux/gardeticket)

Suggestions and bug reports are welcome on either platform.

## License

GardeTicket is free software distributed under the **GNU AGPL v3** license.

---

> **Author**: this guide is proposed by **Amaury aka BlablaLinux**. Find all my services on [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).
