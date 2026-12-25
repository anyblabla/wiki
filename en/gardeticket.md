---
title: GardeTicket - Keep your receipts and warranties on your phone
description: >-
  GardeTicket: free and private app to keep your receipts and track your
  warranties. Photo or PDF, alerts before expiration, works offline. Everything
  stays on your phone. Code on GitHub and Gitea, Debian + nginx deployment.
published: true
date: '2026-12-25T15:19:53.069Z'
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

**GardeTicket** is a web app (PWA) for keeping your warranties, shopping receipts and fuel fill-ups. Everything is stored **only in your phone's browser**: no data is sent to a server.

👉 **Use the app: [gardeticket.blablalinux.be](https://gardeticket.blablalinux.be)** (open it on a smartphone or tablet)

> ℹ️ The app's interface is in French. Button and menu names are given below as they appear on screen, with a translation.

![Preview of the GardeTicket warranties space](gardeticket/apercu.png =33%x) ![Preview of the GardeTicket shopping space and monthly budget](gardeticket/apercu-02.jpg =29%x) ![Preview of the GardeTicket statistics](gardeticket/apercu-03.png =33%x)

## What GardeTicket does

- 🗂️ Sorts your receipts into three separate spaces: **🛡️ Garanties** (Warranties: appliances and invoices under warranty, sortable by category), **🛒 Courses** (Shopping: supermarket receipts with automatic monthly budget and cleanup of receipts older than 3 months) and **⛽ Carburant** (Fuel: *SP95-E10*, *SP98*, *Diesel B7*, *LPG*, *E85* or *Electric kWh* fill-ups with volume, unit price to 3 decimals, odometer reading, monthly budget and +3 months cleanup)
- 🔍 **Automatic reading (OCR)**: the **🔍 Lire (OCR)** (Read) button in the photo toolbar locally pre-fills the date, total amount, already known store and city (as well as fuel details), without ever sending your receipt to a server
- 📋 **Receipt duplication**: the **Dupliquer** (Duplicate) button in a receipt's details quickly pre-fills a new fill-up, shopping receipt or warranty (today's date, no photo)
- 🏙️ **Optional "Ville" (City) field**: add the city (with suggestions and search), with a clean display of the optional fields you filled in (label, city, note) on each receipt
- 🧮 **Automatic calculation at the pump**: as soon as 2 of *Total amount*, *Litres (or kWh)* and *Price / L* are filled in within the Fuel space, the 3rd is calculated automatically
- 📉 **Consumption (L/100 km) and cost per kilometre (€/km)**: automatic estimate between two consecutive fill-ups once mileage and volume are entered (with a badge on each computable fill-up and an average in the fuel *Stats*)
- 💼 **Business receipts**: tick *Ticket professionnel (dépense pro)* (Business receipt) in the form (warranties, shopping or fuel) to show a 💼 *Pro* badge, automatically enable the **Tous / Perso / Pro** (All / Personal / Business) filter, see the business subtotal in the stats and include a *Pro* column (*Oui* / *Non*, yes / no) in the CSV export
- 📑 **Multi-page receipts**: attach up to 6 photos or PDF invoices to one purchase (independent cropping and rotation per page, full-screen browsing and grouped sharing)
- 📷 Takes a photo of a receipt (automatic cropping and black and white "scanner" filter enabled by default for sharp, lightweight scans) or imports a PDF invoice
- 📄 **After-sales PDF summary** (`📄 Dossier PDF`): generates, 100% locally, an A4 file in the colours of the active theme containing the warranty information, serial number and all supporting documents of the receipt
- 📅 Calculates the warranty end date (1, 2, 3, 5 years or lifetime) and shows colour markers: green, orange (less than 3 months), grey (expired)
- 🔔 Shows an alert banner before expiry and creates a reminder in your calendar (`.ics` file) with a customisable delay (**15, 30 or 60 days** before the end, remembered locally)
- 🔍 Finds a purchase by combining search (item, store/station, city, category, fuel or serial number), warranty status, category filter and the **Perso / Pro** filter
- 📊 Shows detailed spending statistics (three dedicated tabs, **Garanties**, **Courses** and **Carburant**: total tracked amount, business subtotal, value still under warranty, monthly average, average basket, largest receipt, volume and weighted average price / L, average consumption, average cost per km, breakdown by year, category and store/station) and exports them as **CSV** (compatible with Excel and LibreOffice Calc)
- 📤 Shares all photos or PDF invoices of a receipt with an after-sales service in one go
- 💾 Tracks your unsaved changes (counter and gentle reminder), exports your receipts locally (`.json`), sends them to your cloud (`.txt`) and restores them without duplicates
- ☰ **Clean mobile interface**: compact header with direct access to **📊 Stats** and a **☰ Menu** dropdown containing the user guide, themes, what's new, upcoming features and the **❤️ Soutenir** (Support) link (also in the footer)
- 🎨 Offers 8 colour themes (the palette closes automatically after you choose), with automatic light or dark mode and a full-bleed SVG favicon
- 📴 Works without an internet connection *(only the first load of the OCR engine needs one)*

## Automatic receipt reading (OCR)

**OCR** (*Optical Character Recognition*) reads the text on a receipt photo to quickly pre-fill the form. The **Tesseract.js** engine is loaded on demand, but the analysis happens **locally in your browser**: your receipt photo never leaves your phone.

**How to use it:**

1. Add a **photo** of a receipt (or tap **✏️ Modifier** (Edit) on an existing receipt).
2. Tap **🔍 Lire (OCR)** above the preview.
3. Wait a few seconds, then **always check** the pre-filled fields before saving.

> ℹ️ OCR replaces the date if a valid date is detected, and only fills the other fields (store, city, total, fuel) if they are still empty.

**What can be detected:**

- **Shopping and warranties**: receipt date, total amount, store name and city (*only if they already exist in your saved receipts*, with whole-word matching to avoid false positives).
- **Fuel**: in addition to date and total, the fuel type (`SP95-E10`, `SP98`, `Diesel`, `GPL`, `E85`, `kWh`), volume and price per litre.

**Limits and tips:**

- **Sharp, straight photo**: the sharper, better lit and larger the text, the better the chances of success. Very long, crumpled or tiny-print receipts are harder to read.
- **Stylised logos**: store names drawn as logos, framed or curved may not be recognised.
- **Deliberately not detected**: the item name for a warranty (too unreliable with abbreviated labels) and the content of PDF files (OCR only reads images).
- **Black and white scanner**: enabling this option often improves reading of faded thermal receipts.

## Installing the app on your phone

GardeTicket opens in the browser, but you can install it like a real app:

- **Android** (Chrome, Vivaldi, Brave…): menu (three dots) → *Add to Home screen* or *Install app*
- **iPhone** (Safari): *Share* button → *Add to Home Screen*

> ℹ️ The app is designed for smartphones and tablets: access from a desktop computer is deliberately blocked.

## Privacy and backups

Your receipts stay in your phone's browser (even when using OCR). If you clear the browser data, uninstall it or change phones, **they will be erased**.

Remember to regularly use the **💾 Sauvegarder** (Save) button (or **🌐 Vers le cloud**, To the cloud) and keep the resulting file somewhere safe. The **📂 Restaurer** (Restore) button recovers everything (`.json` or `.txt` files), without duplicates.

## Self-hosting GardeTicket

The app is a simple static site (HTML, CSS, JavaScript), with no database or build step (only Tesseract.js is loaded on demand from a CDN when you use the OCR button). You can host it yourself to keep control of your instance.

**What you need:**

- a server (a virtual machine, an LXC container or a Raspberry Pi is enough);
- a **dedicated domain or subdomain**: the app must be published at the root (`/`);
- **HTTPS**, required to install the app on a phone, use offline mode and access the camera.

**Which option should you choose?**

| Option | For whom? |
| --- | --- |
| **1. Docker Compose** | Recommended if you already self-host your services with Docker |
| **2. Script behind a reverse proxy** | Debian 13 server with Nginx Proxy Manager (or another) for HTTPS |
| **3. Standalone script** | Debian 13 server handling HTTPS itself with Let's Encrypt |

### Option 1: with Docker Compose (recommended)

The multi-architecture image (`linux/amd64` and `linux/arm64`) is published automatically on the GitHub Container Registry (`ghcr.io/anyblabla/gardeticket:latest`) and on my Gitea (`gitea.blablalinux.be/blablalinux/gardeticket:latest`).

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

### 🏷️ Available Docker tags

- `:latest`: latest recommended stable version (`main` branch).
- `:2.20` (or `:v2.20`): specific version, ideal to pin your installation and avoid automatic updates.
- `:dev`: development version (`dev` branch). It contains new features being tested and may be unstable: for testing only, not daily use.

To test the `dev` branch in your `docker-compose.yml`, simply replace `:latest` with `:dev` (with the usual `"8080:80"` port mapping).

> ℹ️ Even when hosted with Docker, the app remains **100% client-side**: no volume is needed (and adding one would block the image's automatic updates), receipts stay in each phone's browser.

<details>
<summary>Customising the app files with Docker (advanced)</summary>

If you want to edit the HTML/CSS/JS yourself while using Docker, first extract the web folder from the container before mounting it as a volume (automatic interface updates will then no longer apply):

```bash
docker cp gardeticket:/var/www/gardeticket ./www
```

Then add the volume to `docker-compose.yml` and restart the container:

```yaml
    volumes:
      - ./www:/var/www/gardeticket:ro
```

</details>

The app then answers over HTTP on port `8080` of your server. Put the container behind an **HTTPS** reverse proxy (see [Nginx Proxy Manager settings](#nginx-proxy-manager-settings)).

### Option 2: with the install script, behind a reverse proxy (Debian 13)

The repository contains a script that installs nginx and deploys the files to `/var/www/gardeticket`:

```bash
sudo apt-get install -y git

git clone https://github.com/anyblabla/gardeticket.git

cd gardeticket

sudo bash deploy/install.sh
```

The server then serves the app over HTTP on port `80` with a minimal vhost. All that remains is to configure your reverse proxy (see [Nginx Proxy Manager settings](#nginx-proxy-manager-settings)).

### Option 3: with the install script, as a standalone server (Let's Encrypt HTTPS)

```bash
sudo bash deploy/install.sh --standalone --domain tickets.example.com --email you@example.com
```

The nginx vhost then handles the security headers, CSP, desktop blocking and Let's Encrypt certificate itself. If you want to use OCR in standalone mode, remember to adapt the vhost's `Content-Security-Policy` directive using the directives below.

<details>
<summary>The <code>install.sh</code> script options</summary>

| Option | Effect |
| --- | --- |
| `--domain NAME` | vhost domain name (default: default site) |
| `--standalone` | standalone vhost (headers, CSP, desktop blocking) |
| `--email ADDRESS` | Let's Encrypt HTTPS (implies `--standalone`, requires `--domain`) |
| `--web-root PATH` | publishing folder (default `/var/www/gardeticket`) |
| `--allow-desktop` | with `--standalone`: does not block desktop computers |
| `--update` | only redeploys the files, without touching nginx |
| `--force-nginx` | regenerates the vhost even if it already exists |
| `--uninstall` | removes the site (nginx stays installed) |

The script can be run again: an existing vhost is not overwritten (except with `--force-nginx`) and the previous site content is kept in `/var/backups/gardeticket/previous`.

</details>

### Nginx Proxy Manager settings

For options 1 and 2, here are the host settings in NPM:

- **Details**: `http`, server IP, port `8080` (Docker) or `80` (script);
- **SSL**: certificate, *Force SSL*, *HTTP/2*, *HSTS*;
- **Custom Nginx configuration**: paste the content of [`deploy/npm-advanced-config.conf`](https://github.com/anyblabla/gardeticket/blob/main/deploy/npm-advanced-config.conf) (security headers, CSP, desktop blocking);
- **"Mobile only" 403 page**: copy [`deploy/403_gardeticket/index.html`](https://github.com/anyblabla/gardeticket/blob/main/deploy/403_gardeticket/index.html) into NPM's `data/403_gardeticket/` folder (visible inside the container as `/data/403_gardeticket/`). This is what desktop visitors will see;
- **Custom locations**:
  - add `/sw.js` (to `http://<SERVER_IP>:<PORT>`) with `Cache-Control "no-cache, no-store, must-revalidate"` and `X-Content-Type-Options "nosniff"`, to prevent an old service worker from staying cached;
  - to allow on-demand loading of **Tesseract.js (OCR)**, use these headers in the `/` location (without touching `/sw.js` or the desktop blocking):

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(self), microphone=(), geolocation=(), payment=()" always;
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'wasm-unsafe-eval' blob: https://cdn.jsdelivr.net; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; frame-src 'self' data: blob:; object-src 'self' data: blob:; manifest-src 'self'; worker-src 'self' blob: https://cdn.jsdelivr.net; connect-src 'self' data: blob: https://cdn.jsdelivr.net https://tessdata.projectnaptha.com;" always;
```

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

> ⚠️ The service worker caches files for offline use. If you modify files in `app/` yourself, increment `CACHE_NAME` in `app/sw.js` (for example `gardeticket-v47`), otherwise phones will keep the old version.

## Important points

- **HTTPS required**: without it, the service worker and app installation do not work.
- **Publish at the root of a domain or subdomain**: `manifest.json` and `sw.js` use absolute paths (`/`, `/icon-192.png`…).
- **CSP adapted for OCR**: no inline JavaScript in the pages (`theme-init.js`, no `onclick="…"`), but on-demand loading of Tesseract.js requires `'wasm-unsafe-eval'`, `blob:`, `https://cdn.jsdelivr.net` (`script-src`, `worker-src`, `connect-src`) and `https://tessdata.projectnaptha.com` (`connect-src`).
- **Mobile only**: desktop blocking relies on the User-Agent, so it can be bypassed. The `Uptime-Kuma` exception lets monitoring through.

## Having trouble?

- **The "Install app" button does not appear, or the camera does not work**: check that the site is served over **HTTPS**.
- **Automatic reading (OCR) does not start or shows an error**: check that the CSP allows `'wasm-unsafe-eval'`, `blob:`, `https://cdn.jsdelivr.net` and `https://tessdata.projectnaptha.com`, and that the phone has an internet connection the first time the engine loads. OCR only reads images (not PDFs).
- **The old version shows after an update**: check the custom `/sw.js` location (no cache) and, if you modified files, the `CACHE_NAME` number in `app/sw.js`.
- **An "access denied" page appears on a computer**: this is the deliberate desktop blocking. In standalone mode, you can remove it with `--allow-desktop`.
- **My receipts have disappeared**: they are stored in the browser, so they are erased if its data was cleared. Use **📂 Restaurer** with your latest backup.

## Source code

The code is free and available in two identical repositories:

- 🐙 **GitHub**: [github.com/anyblabla/gardeticket](https://github.com/anyblabla/gardeticket)
- 🍵 **Gitea** (my instance): [gitea.blablalinux.be/blablalinux/gardeticket](https://gitea.blablalinux.be/blablalinux/gardeticket)

Suggestions and bug reports are welcome on either. If the app is useful to you, you can also support the project at [blablalinux.be/soutenir](https://blablalinux.be/soutenir/).

## License

GardeTicket is free software distributed under the **GNU AGPL v3** license.

---

> **Author**: this guide is brought to you by **Amaury aka BlablaLinux**. Find all my services at [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).
