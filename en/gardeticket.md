---
title: GardeTicket - Keep your receipts and warranties on your phone
description: >-
  GardeTicket: free and private app to keep your receipts and track your
  warranties. Photo or PDF, alerts before expiration, works offline. Everything
  stays on your phone. Code on GitHub and Gitea, Debian + nginx deployment.
published: true
date: '2026-12-05T01:08:55.330Z'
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

**GardeTicket** is a progressive web app (PWA) for keeping track of your warranties and grocery receipts. Everything is stored **locally in your phone's browser only**: no data is ever sent to a server.

👉 **Use the app: [gardeticket.blablalinux.be](https://gardeticket.blablalinux.be)** (open from a smartphone or tablet)

![GardeTicket Warranties space preview](gardeticket/apercu.png =33%x) ![GardeTicket Groceries space and monthly budget preview](gardeticket/apercu-02.jpg =29%x) ![GardeTicket Statistics preview](gardeticket/apercu-03.png =33%x)

## What GardeTicket Does

- 🗂️ Split your purchases into two dedicated spaces: **🛡️ Warranties** (covered devices and invoices, organized by category) and **🛒 Groceries** (supermarket receipts with automatic monthly budget calculation and cleanup of receipts older than 3 months)
- 📑 **Multi-page receipts**: attach up to 6 photos or PDF invoices to a single purchase (independent cropping and rotation per page, fullscreen navigation, and grouped sharing)
- 📷 Snap a receipt photo (automatic cropping and black-and-white "scanner" filter enabled by default for crisp, lightweight scans) or import a PDF invoice
- 📄 **After-sales PDF summary export** (`📄 Dossier PDF`): generate a 100% local A4 PDF document styled with your active theme, containing warranty details, serial number, and all attached receipt pages
- 📅 Calculate warranty expiration dates (1, 2, 3, 5 years, or lifetime) with clear color badges: green, orange (under 3 months left), and gray (expired)
- 🔔 Display an alert banner before expiration and create a calendar reminder (`.ics` file) 30 days prior to the end date
- 🔍 Find any purchase by combining search (item, store, category, or serial number), warranty status, and category filters
- 📊 View detailed purchase statistics (dedicated Warranties and Groceries tabs: total tracked amount, value still under warranty, monthly average, average basket, largest receipt, and breakdowns by year, category, and store)
- 📤 Share all photos or PDF invoices of a receipt in one go with customer support or after-sales service
- 💾 Track unsaved changes (badge counter and gentle reminder), export backups locally (`.json`), send them to your cloud (`.txt`), and restore without duplicates
- 🎨 Choose from 8 color themes with automatic light or dark mode
- 📴 Works completely offline

## Install the App on Your Phone

GardeTicket runs in your browser, and you can install it like a native app:

- **Android** (Chrome, Vivaldi, Brave…): browser menu (three dots) → *Add to Home screen* or *Install app*
- **iPhone** (Safari): *Share* button → *Add to Home Screen*

> ℹ️ The app is designed for smartphones and tablets: desktop access is intentionally blocked.

## Privacy and Backups

Your receipts stay inside your phone's browser storage. If you clear your browser data, uninstall the browser, or switch phones, **they will be deleted**.

Make sure to regularly use the **💾 Sauvegarder** (Save) or **🌐 Vers le cloud** (To cloud) button and keep the backup file in a safe place. The **📂 Restaurer** (Restore) button lets you recover everything (`.json` or `.txt` files) without creating duplicates.

## Self-Hosting GardeTicket

The application is a pure static site (HTML, CSS, JavaScript) with no database or external dependencies. You can host it yourself to stay in full control of your instance.

**What you need:**

- a server (a virtual machine, an LXC container, or a Raspberry Pi is plenty);
- a **dedicated domain or subdomain**: the app must be served at the root path (`/`);
- **HTTPS**, required to install the PWA on mobile devices, enable offline mode, and access the camera.

**Which option should you choose?**

| Option | Best for |
| --- | --- |
| **1. Docker Compose** | Recommended if you already self-host services with Docker |
| **2. Script behind a reverse proxy** | Debian 13 server using Nginx Proxy Manager (or similar) for HTTPS |
| **3. Standalone script** | Debian 13 server handling HTTPS directly with Let's Encrypt |

### Option 1: Using Docker Compose (Recommended)

The multi-architecture image (`linux/amd64` and `linux/arm64`) is built and published automatically to GitHub Container Registry (`ghcr.io/anyblabla/gardeticket:latest`) and my Gitea instance (`gitea.blablalinux.be/blablalinux/gardeticket:latest`).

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

> ℹ️ Even when self-hosted with Docker, the app remains **100% client-side**: no persistent volume is needed (and mounting one would prevent automatic image updates), as receipts are stored directly in each phone's browser.

<details>
<summary>Customizing app files with Docker (Advanced)</summary>

If you want to edit the HTML/CSS/JS files yourself while using Docker, first extract the web directory from the container before mounting it as a volume (note that automatic UI updates will no longer apply):

```bash
docker cp gardeticket:/var/www/gardeticket ./www
```

Then add the volume to `docker-compose.yml` and restart the container:

```yaml
    volumes:
      - ./www:/var/www/gardeticket:ro
```

</details>

The app will then listen over HTTP on port `8080` of your server. Place the container behind a reverse proxy with **HTTPS** (see [Nginx Proxy Manager Settings](#nginx-proxy-manager-settings)).

### Option 2: Using the Install Script Behind a Reverse Proxy (Debian 13)

The repository includes an installation script that sets up nginx and deploys the files to `/var/www/gardeticket`:

```bash
sudo apt-get install -y git
git clone [https://github.com/anyblabla/gardeticket.git](https://github.com/anyblabla/gardeticket.git)
cd gardeticket
sudo bash deploy/install.sh
```

The server will serve the app over HTTP on port `80` with a minimal vhost. All that remains is configuring your reverse proxy (see [Nginx Proxy Manager Settings](#nginx-proxy-manager-settings)).

### Option 3: Using the Install Script as a Standalone Server (Let's Encrypt HTTPS)

```bash
sudo bash deploy/install.sh --standalone --domain tickets.example.com --email you@example.com
```

The nginx vhost will then handle security headers, CSP, desktop blocking, and the Let's Encrypt certificate directly.

<details>
<summary><code>install.sh</code> script options</summary>

| Option | Effect |
| --- | --- |
| `--domain NAME` | vhost domain name (default: default site) |
| `--standalone` | standalone vhost (security headers, CSP, desktop blocking) |
| `--email ADDRESS` | Let's Encrypt HTTPS (implies `--standalone`, requires `--domain`) |
| `--web-root PATH` | web root directory (default `/var/www/gardeticket`) |
| `--allow-desktop` | with `--standalone`: allow desktop browsers |
| `--update` | redeploy app files only without touching nginx config |
| `--force-nginx` | regenerate the vhost even if it already exists |
| `--uninstall` | remove the site (leaves nginx installed) |

The script is idempotent: an existing vhost is not overwritten (unless `--force-nginx` is passed) and the previous site files are backed up to `/var/backups/gardeticket/previous`.

</details>

### Nginx Proxy Manager Settings

For options 1 and 2, configure your proxy host in NPM as follows:

- **Details**: `http`, server IP, port `8080` (Docker) or `80` (script);
- **SSL**: SSL certificate, *Force SSL*, *HTTP/2 Support*, *HSTS Enabled*;
- **Custom Nginx Configuration**: paste the contents of [`deploy/npm-advanced-config.conf`](https://github.com/anyblabla/gardeticket/blob/main/deploy/npm-advanced-config.conf) (security headers, CSP, desktop browser blocking);
- **403 "Mobile Only" Page**: copy [`deploy/403_gardeticket/index.html`](https://github.com/anyblabla/gardeticket/blob/main/deploy/403_gardeticket/index.html) into NPM's `data/403_gardeticket/` directory (mounted inside the container at `/data/403_gardeticket/`). This is the page shown to desktop visitors;
- **Custom Locations**: add `/sw.js` (pointing to `http://<SERVER_IP>:<PORT>`) with `Cache-Control "no-cache, no-store, must-revalidate"` and `X-Content-Type-Options "nosniff"` so an outdated service worker is never cached.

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

> ⚠️ The service worker caches files for offline use. If you modify files inside `app/` yourself, increment `CACHE_NAME` in `app/sw.js` (for example `gardeticket-v36`), otherwise phones will keep serving the cached version.

## Important Notes

- **HTTPS is required**: without it, the service worker and home-screen installation will not work.
- **Host at the root of a domain or subdomain**: `manifest.json` and `sw.js` reference root-relative paths (`/`, `/icon-192.png`…).
- **Strict CSP** (`script-src 'self'`): no inline JavaScript is allowed in HTML files (hence `theme-init.js`), and no inline `onclick="…"` attributes are used.
- **Mobile only**: desktop blocking relies on User-Agent detection and can therefore be bypassed. An exception for `Uptime-Kuma` allows monitoring checks to pass.

## Troubleshooting

- **The "Install app" button does not appear, or the camera does not work**: make sure the site is served over **HTTPS**.
- **An older version still appears after updating**: check the `/sw.js` custom location (no-cache headers) and, if you edited files manually, verify that `CACHE_NAME` was incremented in `app/sw.js`.
- **An "Access denied" page appears on desktop**: this is the intentional desktop browser block. In standalone mode, you can disable it with `--allow-desktop`.
- **My receipts disappeared**: receipts are stored in browser storage and are wiped if site data is cleared. Use **📂 Restaurer** with your latest backup file.

## Source Code

The source code is free and open-source, mirrored across two identical repositories:

- 🐙 **GitHub**: [github.com/anyblabla/gardeticket](https://github.com/anyblabla/gardeticket)
- 🍵 **Gitea** (self-hosted): [gitea.blablalinux.be/blablalinux/gardeticket](https://gitea.blablalinux.be/blablalinux/gardeticket)

Suggestions and bug reports are welcome on either platform.

## License

GardeTicket is free software licensed under the **GNU AGPL v3**.

---

> **Author**: this guide is proposed by **Amaury aka BlablaLinux**. Find all my services on [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).
