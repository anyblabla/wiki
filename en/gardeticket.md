---
title: GardeTicket - Keep your receipts and warranties on your phone
description: >-
  GardeTicket: free and private app to keep your receipts and track your
  warranties. Photo or PDF, alerts before expiration, works offline. Everything
  stays on your phone. Code on GitHub and Gitea, Debian + nginx deployment.
published: true
date: '2026-12-22T21:47:55.828Z'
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

**GardeTicket** is a web app (PWA) to store your warranties, grocery receipts, and fuel fill-ups. Everything is stored **solely in your phone's browser**: no data is ever sent to a server.

👉 **Use the app: [gardeticket.blablalinux.be](https://gardeticket.blablalinux.be)** (open from a smartphone or tablet)

![GardeTicket Warranties space preview](gardeticket/apercu.png =33%x) ![GardeTicket Groceries space and monthly budget preview](gardeticket/apercu-02.jpg =29%x) ![GardeTicket statistics preview](gardeticket/apercu-03.png =33%x)

## What GardeTicket Does

- 🗂️ Separate your receipts into three dedicated spaces: **🛡️ Warranties** (covered devices and invoices, sorted by category), **🛒 Groceries** (supermarket receipts with automatic monthly budget calculation and cleanup for receipts older than 3 months), and **⛽ Fuel** (fill-ups for *SP95-E10*, *SP98*, *Diesel B7*, *LPG*, *E85*, or *Electric kWh* with volume, unit price to 3 decimal places, odometer reading, monthly budget, and 3-month cleanup)
- 🧮 **Automatic pump calculation**: as soon as 2 values among *Total amount*, *Liters (or kWh)*, and *Price / L* are entered in the Fuel space, the 3rd one is calculated automatically
- 📉 **Fuel consumption tracking (L/100 km)**: automatic estimation between two consecutive fill-ups once odometer reading and volume are entered (with a badge on each fill-up and the average in *Stats*)
- 💼 **Business receipts**: check *Business receipt (expense)* in the form (warranties, groceries, or fuel) to display a 💼 *Pro* badge, automatically enable the **All / Personal / Pro** filter, see the business subtotal in stats, and include a *Pro* column (*Yes* / *No*) in CSV exports
- 📑 **Multi-page receipts**: attach up to 6 photos or PDF invoices to a single purchase (independent cropping and rotation per page, full-screen viewer, and grouped sharing)
- 📷 Snap a photo of a receipt (automatic cropping and black-and-white "scanner" filter enabled by default for crisp, lightweight scans) or import a PDF invoice
- 📄 **Warranty PDF summary export** (`📄 Dossier PDF`): generate a 100% local A4 file styled with the active theme containing warranty details, serial number, and all attached receipts
- 📅 Calculate warranty expiration (1, 2, 3, 5 years, or lifetime) with color indicators: green, orange (less than 3 months left), gray (expired)
- 🔔 Display an alert banner before expiration and create a calendar reminder (`.ics` file) with a customizable lead time (**15, 30, or 60 days** before expiration, saved locally)
- 🔍 Find any purchase by combining search (item, store/station, category, fuel type, or serial number), warranty status, category filter, and **Personal / Pro** filter
- 📊 View detailed spending statistics (three dedicated tabs for **Warranties**, **Groceries**, and **Fuel**: total tracked, pro subtotal, value still under warranty, monthly average, average basket, largest receipt, volume and weighted average price / L, average fuel consumption, breakdown by year, category, and store/station) and export them to **CSV** (compatible with Excel and LibreOffice Calc)
- 📤 Share all photos or PDF invoices of a receipt in one go with customer support
- 💾 Track unsaved changes (counter and gentle reminder), export your receipts locally (`.json`), send them to your cloud (`.txt`), and restore them without duplicates
- ☰ **Clean mobile interface**: compact header with direct access to **📊 Stats** and a **☰ Menu** dropdown grouping the user guide, themes, changelog, and upcoming features
- 🎨 Choose from 8 color themes (the palette closes automatically after selection), with automatic light/dark mode and a full-frame SVG favicon
- 📴 Works offline

## Install the App on Your Phone

GardeTicket opens in your browser, and you can install it like a native app:

- **Android** (Chrome, Vivaldi, Brave…): menu (three dots) → *Add to Home screen* or *Install app*
- **iPhone** (Safari): *Share* button → *Add to Home Screen*

> ℹ️ The app is designed for smartphones and tablets: desktop computer access is intentionally blocked.

## Privacy and Backups

Your receipts stay in your phone's browser. If you clear your browser data, uninstall it, or switch phones, **they will be erased**.

Remember to regularly use the **💾 Save** (or **🌐 To cloud**) button and keep the generated file in a safe place. The **📂 Restore** button lets you recover everything (`.json` or `.txt` files) without duplicates.

## Self-Hosting GardeTicket

The app is a simple static website (HTML, CSS, JavaScript), with no database or dependencies. You can host it yourself to keep full control over your instance.

**What you need:**

- a server (a virtual machine, an LXC container, or a Raspberry Pi is enough);
- a **dedicated domain or subdomain**: the app must be served at the root (`/`);
- **HTTPS**, required to install the app on your phone, use offline mode, and access the camera.

**Which option should you choose?**

| Option | Who is it for? |
| --- | --- |
| **1. Docker Compose** | Recommended if you already self-host services with Docker |
| **2. Script behind a reverse proxy** | Debian 13 server with Nginx Proxy Manager (or similar) handling HTTPS |
| **3. Standalone script** | Debian 13 server managing its own HTTPS with Let's Encrypt |

### Option 1: with Docker Compose (recommended)

The multi-architecture image (`linux/amd64` and `linux/arm64`) is published automatically on GitHub Container Registry (`ghcr.io/anyblabla/gardeticket:latest`) and on my Gitea instance (`gitea.blablalinux.be/blablalinux/gardeticket:latest`).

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
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1/ > /dev/null || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
YAML

docker compose up -d
```

### 🏷️ Available Docker Tags

- `:latest` — Latest recommended stable release (`main` branch).
- `:2.19` (or `:v2.19`) — Pinned version, ideal for locking your setup and avoiding automatic updates.
- `:dev` — Development build (`dev` branch). Contains features currently being tested and may be unstable: intended for testing only, not daily use.

To test the `dev` branch in your `docker-compose.yml`, simply replace `:latest` with `:dev` (keeping the usual `"8080:80"` port mapping).

> ℹ️ Even when hosted via Docker, the app remains **100% client-side**: no volume is required (and adding one would prevent automatic image updates). Receipts remain stored in each phone's browser.

<details>
<summary>Customize app files with Docker (advanced)</summary>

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

The app then listens in HTTP on port `8080` of your server. Place the container behind a reverse proxy with **HTTPS** (see [Nginx Proxy Manager Settings](#nginx-proxy-manager-settings)).

### Option 2: with the install script, behind a reverse proxy (Debian 13)

The repository includes a script that installs nginx and deploys the files to `/var/www/gardeticket`:

```bash
sudo apt-get install -y git

git clone https://github.com/anyblabla/gardeticket.git

cd gardeticket

sudo bash deploy/install.sh
```

The server then serves the app in HTTP on port `80` with a minimal vhost. You only need to configure your reverse proxy (see [Nginx Proxy Manager Settings](#nginx-proxy-manager-settings)).

### Option 3: with the install script, as a standalone server (Let's Encrypt HTTPS)

```bash
sudo bash deploy/install.sh --standalone --domain tickets.example.com --email you@example.com
```

The nginx vhost then handles security headers, CSP, desktop blocking, and the Let's Encrypt certificate directly.

<details>
<summary><code>install.sh</code> script options</summary>

| Option | Effect |
| --- | --- |
| `--domain NAME` | vhost domain name (default: default site) |
| `--standalone` | standalone vhost (headers, CSP, desktop blocking) |
| `--email ADDRESS` | Let's Encrypt HTTPS (implies `--standalone`, requires `--domain`) |
| `--web-root PATH` | web root directory (default `/var/www/gardeticket`) |
| `--allow-desktop` | with `--standalone`: do not block desktop computers |
| `--update` | redeploy files only, without touching nginx |
| `--force-nginx` | regenerate the vhost even if it already exists |
| `--uninstall` | remove the site (nginx stays installed) |

The script is idempotent: an existing vhost is not overwritten (unless `--force-nginx` is passed) and previous site files are backed up to `/var/backups/gardeticket/previous`.

</details>

### Nginx Proxy Manager Settings

For options 1 and 2, here are the host settings in NPM:

- **Details**: `http`, server IP, port `8080` (Docker) or `80` (script);
- **SSL**: certificate, *Force SSL*, *HTTP/2*, *HSTS*;
- **Custom Nginx Configuration**: paste the content of [`deploy/npm-advanced-config.conf`](https://github.com/anyblabla/gardeticket/blob/main/deploy/npm-advanced-config.conf) (security headers, CSP, desktop blocking);
- **403 "mobile only" page**: copy [`deploy/403_gardeticket/index.html`](https://github.com/anyblabla/gardeticket/blob/main/deploy/403_gardeticket/index.html) into NPM's `data/403_gardeticket/` folder (mounted inside the container at `/data/403_gardeticket/`). This is what desktop visitors will see;
- **Custom Locations**: add `/sw.js` (forwarding to `http://<SERVER_IP>:<PORT>`) with `Cache-Control "no-cache, no-store, must-revalidate"` and `X-Content-Type-Options "nosniff"`, to prevent an old service worker from staying cached.

## Updating

**With Docker Compose:**

```bash
docker compose pull && docker compose up -d
```

Also compatible with Watchtower for automatic updates.

**With the install script:**

```bash
cd gardeticket
git pull
sudo bash deploy/install.sh --update
```

> ⚠️ The service worker caches files for offline use. If you modify files inside `app/` yourself, increment `CACHE_NAME` in `app/sw.js` (for example `gardeticket-v47`), otherwise phones will keep serving the previous version.

## Important Notes

- **HTTPS required**: without it, the service worker and app installation will not work.
- **Serve at the root of a domain or subdomain**: `manifest.json` and `sw.js` use absolute paths (`/`, `/icon-192.png`…).
- **Strict CSP** (`script-src 'self'`): no inline JavaScript in pages (hence `theme-init.js`), and no inline `onclick="…"` handlers either.
- **Mobile only**: desktop blocking relies on the User-Agent, so it can be bypassed. The `Uptime-Kuma` exception allows monitoring requests through.

## Troubleshooting

- **The "Install app" button doesn't appear, or the camera doesn't work**: make sure the site is served over **HTTPS**.
- **The old version still shows after an update**: check the `/sw.js` custom location (no-cache) and, if you edited files manually, the `CACHE_NAME` number in `app/sw.js`.
- **An "access denied" page shows on desktop**: this is the intentional desktop block. In standalone mode, you can disable it with `--allow-desktop`.
- **My receipts disappeared**: they are stored in the browser, so they are wiped if browser data was cleared. Use **📂 Restore** with your latest backup.

## Source Code

The source code is free and available on two mirrored repositories:

- 🐙 **GitHub**: [github.com/anyblabla/gardeticket](https://github.com/anyblabla/gardeticket)
- 🍵 **Gitea** (my instance): [gitea.blablalinux.be/blablalinux/gardeticket](https://gitea.blablalinux.be/blablalinux/gardeticket)

Suggestions and bug reports are welcome on either platform.

## License

GardeTicket is free software licensed under the **GNU AGPL v3**.

---

> **Author**: this guide is proposed by **Amaury aka BlablaLinux**. Find all my services on [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).
