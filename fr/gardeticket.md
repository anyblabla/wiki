---
title: GardeTicket - Garde tes tickets et garanties sur ton téléphone
description: >-
  GardeTicket : application libre et privée pour garder tes tickets de caisse et
  suivre tes garanties. Photo ou PDF, alertes avant expiration, fonctionne hors
  ligne. Tout reste sur ton téléphone. Code sur GitHub et Gitea, déploiement
  Debian + nginx.
published: true
date: '2027-01-02T17:47:38.133Z'
tags:
  - gardeticket
  - pwa
  - garantie
  - tickets de caisse
  - vie privée
  - logiciel libre
  - auto hébergement
  - nginx
  - debian
  - debian 13
  - nginx proxy manager
editor: markdown
dateCreated: '2026-11-24T22:43:00.046Z'
---

**GardeTicket** est une application web (PWA) pour garder tes garanties, tes tickets de courses et tes pleins carburant. Tout est stocké **uniquement dans le navigateur de ton téléphone** : aucune donnée n'est envoyée sur un serveur.

👉 **Utiliser l'application : [gardeticket.blablalinux.be](https://gardeticket.blablalinux.be)** (à ouvrir depuis un smartphone ou une tablette)

![Espace Garanties GardeTicket](gardeticket/apercu-01.jpg =27%x) ![Statistiques des courses GardeTicket](gardeticket/apercu-08.jpg =36%x) ![Formulaire Carburant GardeTicket](gardeticket/apercu-06.jpg =22%x)

<details>
<summary>Voir plus d'aperçus (Stats garanties, Menu et Catégories)</summary>

![Statistiques des garanties GardeTicket](gardeticket/apercu-07.jpg =25%x) ![Menu principal GardeTicket](gardeticket/apercu-09.jpg =36%x) ![Filtre par catégories GardeTicket](gardeticket/apercu-10.png =25%x)

</details>

## Ce que fait GardeTicket

- 🗂️ Séparer tes tickets en trois espaces distincts : **🛡️ Garanties** (appareils et factures garantis, classables par catégorie), **🛒 Courses** (tickets de supermarché avec calcul automatique du budget mensuel et nettoyage des tickets de plus de 3 mois) et **⛽ Carburant** (pleins *SP95-E10*, *SP98*, *Diesel B7*, *GPL*, *E85* ou *Électrique kWh* avec volume, prix unitaire à 3 décimales, kilométrage au compteur, budget mensuel et nettoyage +3 mois)
- 🗂️ **Mode compact & tri personnalisable** : trier les tickets par date, montant, *Magasin* ou *Station* (dans *Carburant*) et activer le mode *Compact* pour afficher davantage de tickets à l'écran (choix mémorisés localement)
- 🔍 **Lecture automatique (OCR)** : bouton **🔍 Lire (OCR)** dans la barre d'outils des photos pour préremplir localement la date, le montant total, le magasin et la ville déjà connus (ainsi que les infos carburant), sans jamais envoyer ton ticket sur un serveur
- 📋 **Duplication de ticket** : bouton **Dupliquer** dans la fiche d'un ticket pour préremplir rapidement un nouveau plein, ticket de courses ou garantie (date du jour, sans photo)
- 🏙️ **Champ « Ville » optionnel** : ajout de la ville (avec suggestions et recherche) et affichage propre des champs optionnels renseignés (libellé, ville, note) sur chaque ticket
- 🧮 **Calcul automatique à la pompe** : dès que 2 valeurs parmi *Montant total*, *Litres (ou kWh)* et *Prix / L* sont renseignées dans l'espace Carburant, la 3e est calculée automatiquement
- 📉 **Calcul de consommation (L/100 km) & coût au kilomètre (€/km)** : estimation automatique entre deux pleins consécutifs dès que le kilométrage et le volume sont saisis (avec pastille sur chaque plein calculable et moyenne dans les *Stats* carburant)
- 💼 **Tickets professionnels** : cocher l'option *Ticket professionnel (dépense pro)* dans le formulaire (garanties, courses ou carburant) pour afficher un badge 💼 *Pro*, activer automatiquement le filtre **Tous / Perso / Pro**, voir le sous-total pro dans les stats et inclure une colonne *Pro* (*Oui* / *Non*) dans l'export CSV
- 📑 **Tickets multi-pages** : associer jusqu'à 6 photos ou factures PDF à un même achat (recadrage et rotation indépendants par page, navigation plein écran et partage groupé)
- 📷 Photographier un ticket (recadrage automatique et filtre « scanner » noir et blanc activés par défaut pour des scans nets et légers) ou importer une facture PDF
- 📄 **Export PDF récapitulatif SAV** (`📄 Dossier PDF`) : générer 100 % localement un dossier A4 aux couleurs du thème actif regroupant les informations de garantie, le numéro de série et l'ensemble des justificatifs du ticket
- 📅 Calculer la fin de garantie (1, 2, 3, 5 ans ou à vie) et afficher des repères de couleur : vert, orange (moins de 3 mois), gris (expirée)
- 🔔 Afficher un bandeau d'alerte avant l'expiration et créer un rappel dans ton agenda (fichier `.ics`) avec un délai personnalisable (**15, 30 ou 60 jours** avant la fin, mémorisé localement)
- 🔍 Retrouver un achat en combinant la recherche (objet, magasin/station, ville, catégorie, carburant ou numéro de série), l'état de garantie, le filtre par catégorie et le filtre **Perso / Pro**
- 📊 Consulter les statistiques détaillées de tes dépenses (trois onglets dédiés **Garanties**, **Courses** et **Carburant** : montant total suivi, sous-total pro, valeur encore sous garantie, moyenne mensuelle, panier moyen, plus gros ticket, **graphiques mensuels en SVG** sur les 12 derniers mois, volume et prix moyen pondéré / L, consommation moyenne, coût moyen au km, répartition par année, par catégorie et par magasin/station) et les exporter au format **CSV** (compatible Excel et LibreOffice Calc)
- 📤 Partager en un envoi toutes les photos ou factures PDF du ticket avec un service après-vente
- 💾 Suivre tes modifications non sauvegardées (compteur et rappel doux), exporter tes tickets en local (`.json`), les envoyer vers ton cloud (`.txt`) avec **chiffrement optionnel AES-256** (Web Crypto) et les restaurer sans doublons
- 🔒 **Code PIN de verrouillage local** : protéger l'ouverture de l'application avec un code de 4 à 8 chiffres (haché localement en SHA-256 salé)
- ☰ **Interface mobile épurée** : en-tête compact avec accès direct à **📊 Stats** et un menu déroulant **☰ Menu** regroupant le mode d'emploi, les thèmes, le code PIN, les nouveautés, les fonctions à venir et le lien **❤️ Soutenir** (également présent dans le pied de page)
- 🎨 Choisir parmi 8 thèmes de couleurs (la palette se referme automatiquement après le choix), avec mode clair ou sombre automatique et favicon SVG plein cadre
- 📴 Fonctionner même sans connexion internet *(seul le premier chargement du moteur OCR nécessite une connexion)*

## Lecture automatique des tickets (OCR)

L'**OCR** (*Reconnaissance Optique de Caractères*) permet de lire automatiquement le texte sur la photo d'un ticket pour préremplir rapidement le formulaire. Le moteur **Tesseract.js** est chargé à la demande, mais l'analyse se fait **localement dans ton navigateur** : la photo de ton ticket ne quitte jamais ton téléphone.

**Comment l'utiliser :**

1. Ajoute une **photo** de ticket (ou clique sur **✏️ Modifier** sur un ticket existant).
2. Appuie sur **🔍 Lire (OCR)** au-dessus de l'aperçu.
3. Patiente quelques secondes, puis **vérifie toujours** les champs préremplis avant d'enregistrer.

> ℹ️ L'OCR remplace la date si une date valide est détectée, et ne remplit les autres champs (magasin, ville, total, carburant) que s'ils sont encore vides.

**Ce qui peut être détecté :**

- **Courses & Garanties** : date du ticket, montant total, nom du magasin et ville (*uniquement s'ils existent déjà dans tes tickets enregistrés*, avec correspondance par mot entier pour éviter les faux positifs).
- **Carburant** : en plus de la date et du total, détection du type de carburant (`SP95-E10`, `SP98`, `Diesel`, `GPL`, `E85`, `kWh`), du volume et du prix au litre.

**Limites et conseils :**

- **Photo nette et droite** : plus le texte est net, bien éclairé et écrit assez grand, meilleures sont les chances de réussite. Les tickets très longs, froissés ou en tout petits caractères sont plus difficiles à lire.
- **Logos stylisés** : les noms de magasins dessinés en logo, encadrés ou courbés peuvent ne pas être reconnus.
- **Non détecté volontairement** : le nom de l'objet pour une garantie (trop aléatoire sur des libellés abrégés) et le contenu des fichiers PDF (l'OCR ne lit que les images).
- **Scanner N&B** : activer cette option améliore souvent la lecture sur les tickets thermiques pâles.

## Installer l'application sur ton téléphone

GardeTicket s'ouvre dans le navigateur, mais tu peux l'installer comme une vraie application :

- **Android** (Chrome, Vivaldi, Brave…) : menu (les trois points) → *Ajouter à l'écran d'accueil* ou *Installer l'application*
- **iPhone** (Safari) : bouton *Partager* → *Sur l'écran d'accueil*

> ℹ️ L'application est conçue pour les smartphones et tablettes : l'accès depuis un ordinateur de bureau est volontairement bloqué.

## Vie privée, sécurité et sauvegardes

Tes tickets restent dans le navigateur de ton téléphone (même lors de l'utilisation de l'OCR). Si tu vides les données du navigateur, si tu le désinstalles ou si tu changes de téléphone, **ils seront effacés**.

Pense à utiliser régulièrement le bouton **💾 Sauvegarder** (ou **🌐 Vers le cloud**) et garde le fichier obtenu dans un endroit sûr. Le bouton **📂 Restaurer** permet de tout récupérer (fichiers `.json` ou `.txt`), sans doublons.

- **Sauvegarde chiffrée (AES-256)** : lors de l'export, tu peux saisir un mot de passe optionnel (minimum 6 caractères) pour chiffrer ton fichier localement via Web Crypto (`AES-256-GCM` + `PBKDF2`). L'import détecte automatiquement les fichiers chiffrés et les anciennes sauvegardes en clair restent compatibles.
- **Code PIN local** : depuis **☰ Menu → 🔒 Code PIN**, tu peux activer, modifier ou désactiver un code de 4 à 8 chiffres demandé à l'ouverture de l'application.

> ⚠️ Le mot de passe et le code PIN ne sont stockés nulle part ailleurs. Si tu perds le mot de passe d'une sauvegarde chiffrée, elle ne pourra pas être récupérée. En cas d'oubli du code PIN, effacer les données du navigateur réinitialise aussi tes tickets.

## Héberger GardeTicket chez toi

L'application est un simple site statique (HTML, CSS, JavaScript), sans base de données ni build (seul Tesseract.js est chargé à la demande depuis un CDN lorsque tu utilises le bouton OCR). Tu peux l'héberger toi-même pour garder la maîtrise de ton instance.

**Ce qu'il te faut :**

- un serveur (une machine virtuelle, un conteneur LXC ou un Raspberry Pi suffisent) ;
- un **domaine ou sous-domaine dédié** : l'application doit être publiée à la racine (`/`) ;
- **HTTPS**, obligatoire pour installer l'application sur le téléphone, utiliser le mode hors ligne, accéder à l'appareil photo et utiliser Web Crypto (chiffrement / code PIN).

**Quelle option choisir ?**

| Option | Pour qui ? |
| --- | --- |
| **1. Docker Compose** | Recommandée si tu auto-héberges déjà tes services avec Docker |
| **2. Script derrière un reverse proxy** | Serveur Debian 13 avec Nginx Proxy Manager (ou autre) pour le HTTPS |
| **3. Script autonome** | Serveur Debian 13 qui gère lui-même le HTTPS avec Let's Encrypt |

### Option 1 : avec Docker Compose (recommandé)

L'image multi-architecture (`linux/amd64` et `linux/arm64`) est publiée automatiquement sur le GitHub Container Registry (`ghcr.io/anyblabla/gardeticket:latest`) et sur mon Gitea (`gitea.blablalinux.be/blablalinux/gardeticket:latest`).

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

### 🏷️ Tags Docker disponibles

- `:latest` — Dernière version stable recommandée (branche `main`).
- `:2.21` (ou `:v2.21`) — Version précise, idéale pour figer ton installation et éviter les mises à jour automatiques.
- `:dev` — Version de développement (branche `dev`). Elle contient les nouveautés en cours de test et peut être instable : à réserver aux tests, pas à un usage quotidien.

Pour tester la branche `dev` dans ton `docker-compose.yml`, remplace simplement `:latest` par `:dev` (avec le mapping de port habituel `"8080:80"`).

> ℹ️ Même hébergée via Docker, l'application reste **100 % côté client** : aucun volume n'est nécessaire (et en ajouter un bloquerait les mises à jour automatiques de l'image), les tickets restent stockés dans le navigateur de chaque téléphone.

<details>
<summary>Personnaliser les fichiers de l'application avec Docker (avancé)</summary>

Si tu souhaites modifier toi-même le code HTML/CSS/JS tout en utilisant Docker, extrais d'abord le dossier web du conteneur avant de le monter en volume (les mises à jour automatiques de l'interface ne s'appliqueront alors plus) :

```bash
docker cp gardeticket:/var/www/gardeticket ./www
```

Ajoute ensuite le volume dans `docker-compose.yml` et redémarre le conteneur :

```yaml
    volumes:
      - ./www:/var/www/gardeticket:ro
```

</details>

L'application répond alors en HTTP sur le port `8080` de ton serveur. Place le conteneur derrière un reverse proxy en **HTTPS** (voir [Réglages Nginx Proxy Manager](#réglages-nginx-proxy-manager)).

### Option 2 : avec le script d'installation, derrière un reverse proxy (Debian 13)

Le dépôt contient un script qui installe nginx et déploie les fichiers dans `/var/www/gardeticket` :

```bash
sudo apt-get install -y git

git clone https://github.com/anyblabla/gardeticket.git

cd gardeticket

sudo bash deploy/install.sh
```

Le serveur sert alors l'application en HTTP sur le port `80` avec un vhost minimal. Il ne reste qu'à configurer ton reverse proxy (voir [Réglages Nginx Proxy Manager](#réglages-nginx-proxy-manager)).

### Option 3 : avec le script d'installation, en serveur autonome (HTTPS Let's Encrypt)

Depuis le dossier `gardeticket` cloné comme à l'option 2 :

```bash
sudo bash deploy/install.sh --standalone --domain tickets.exemple.be --email toi@exemple.be
```

Le vhost nginx porte alors lui-même les en-têtes de sécurité, la CSP, le blocage des ordinateurs de bureau et le certificat Let's Encrypt. Si tu veux utiliser l'OCR en mode autonome, pense à adapter la directive `Content-Security-Policy` du vhost avec les directives ci-dessous.

<details>
<summary>Les options du script <code>install.sh</code></summary>

| Option | Effet |
| --- | --- |
| `--domain NOM` | nom de domaine du vhost (défaut : site par défaut) |
| `--standalone` | vhost autonome (en-têtes, CSP, blocage des ordinateurs) |
| `--email ADRESSE` | HTTPS Let's Encrypt (implique `--standalone`, nécessite `--domain`) |
| `--web-root CHEMIN` | dossier de publication (défaut `/var/www/gardeticket`) |
| `--allow-desktop` | avec `--standalone` : n'interdit pas les ordinateurs |
| `--update` | redéploie seulement les fichiers, sans toucher à nginx |
| `--force-nginx` | régénère le vhost même s'il existe déjà |
| `--uninstall` | supprime le site (nginx reste installé) |

Le script est relançable : un vhost existant n'est pas écrasé (sauf avec `--force-nginx`) et l'ancien contenu du site est conservé dans `/var/backups/gardeticket/previous`.

</details>

### Réglages Nginx Proxy Manager

Pour les options 1 et 2, voici les réglages de l'hôte dans NPM :

- **Détails** : `http`, IP du serveur, port `8080` (Docker) ou `80` (script) ;
- **SSL** : certificat, *Forcer SSL*, *HTTP/2*, *HSTS* ;
- **Configuration Nginx personnalisée** : colle le contenu de [`deploy/npm-advanced-config.conf`](https://github.com/anyblabla/gardeticket/blob/main/deploy/npm-advanced-config.conf) (en-têtes de sécurité, CSP, blocage des ordinateurs de bureau) ;
- **Page 403 « mobile uniquement »** : copie [`deploy/403_gardeticket/index.html`](https://github.com/anyblabla/gardeticket/blob/main/deploy/403_gardeticket/index.html) dans le dossier `data/403_gardeticket/` de NPM (visible dans le conteneur sous `/data/403_gardeticket/`). C'est ce que verront les visiteurs sur ordinateur ;
- **Emplacements personnalisés** :
  - ajoute `/sw.js` (vers `http://<IP_SERVEUR>:<PORT>`) avec `Cache-Control "no-cache, no-store, must-revalidate"` et `X-Content-Type-Options "nosniff"`, pour éviter qu'un vieux service worker reste en cache ;
  - pour autoriser le chargement à la demande de **Tesseract.js (OCR)**, utilise ces en-têtes dans l'emplacement `/` (sans toucher à `/sw.js` ni au blocage des ordinateurs) :

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(self), microphone=(), geolocation=(), payment=()" always;
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'wasm-unsafe-eval' blob: https://cdn.jsdelivr.net; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; frame-src 'self' data: blob:; object-src 'self' data: blob:; manifest-src 'self'; worker-src 'self' blob: https://cdn.jsdelivr.net; connect-src 'self' data: blob: https://cdn.jsdelivr.net https://tessdata.projectnaptha.com;" always;
```

## Mettre à jour

**Avec Docker Compose :**

```bash
docker compose pull && docker compose up -d
```

Compatible aussi avec Watchtower pour des mises à jour automatiques.

**Avec le script d'installation :**

```bash
cd gardeticket
git pull
sudo bash deploy/install.sh --update
```

> ⚠️ Le service worker met les fichiers en cache hors ligne. Si tu modifies toi-même les fichiers de `app/`, incrémente `CACHE_NAME` dans `app/sw.js` (par exemple `gardeticket-v77`), sinon les téléphones garderont l'ancienne version.

## Points importants

- **HTTPS obligatoire** : sans lui, le service worker, l'installation en application et Web Crypto (chiffrement / code PIN) ne fonctionnent pas.
- **Publier à la racine d'un domaine ou sous-domaine** : `manifest.json` et `sw.js` utilisent des chemins absolus (`/`, `/icon-192.png`…).
- **CSP adaptée pour l'OCR** : aucun JavaScript inline dans les pages (`theme-init.js`, aucun `onclick="…"`), mais le chargement à la demande de Tesseract.js nécessite `'wasm-unsafe-eval'`, `blob:`, `https://cdn.jsdelivr.net` (`script-src`, `worker-src`, `connect-src`) et `https://tessdata.projectnaptha.com` (`connect-src`).
- **Mobile uniquement** : le blocage des ordinateurs repose sur le User-Agent, il est donc contournable. L'exception `Uptime-Kuma` laisse passer la supervision.

## Un souci ?

- **Le bouton « Installer l'application » n'apparaît pas, ou l'appareil photo ne fonctionne pas** : vérifie que le site est bien servi en **HTTPS**.
- **La lecture automatique (OCR) ne se lance pas ou affiche une erreur** : vérifie que la CSP autorise bien `'wasm-unsafe-eval'`, `blob:`, `https://cdn.jsdelivr.net` et `https://tessdata.projectnaptha.com`, et que le téléphone a une connexion internet lors du premier chargement du moteur. L'OCR ne lit que les images (pas les PDF).
- **L'ancienne version s'affiche après une mise à jour** : vérifie l'emplacement personnalisé `/sw.js` (sans cache) et, si tu as modifié les fichiers, le numéro `CACHE_NAME` dans `app/sw.js`.
- **Une page « accès refusé » s'affiche sur ordinateur** : c'est le blocage volontaire des ordinateurs de bureau. En mode autonome, tu peux l'enlever avec `--allow-desktop`.
- **Mes tickets ont disparu** : ils sont stockés dans le navigateur, donc effacés si ses données ont été vidées. Utilise **📂 Restaurer** avec ta dernière sauvegarde.

## Code source

Le code est libre et disponible sur deux dépôts identiques :

- 🐙 **GitHub** : [github.com/anyblabla/gardeticket](https://github.com/anyblabla/gardeticket)
- 🍵 **Gitea** (mon instance) : [gitea.blablalinux.be/blablalinux/gardeticket](https://gitea.blablalinux.be/blablalinux/gardeticket)

Les suggestions et signalements de problèmes sont les bienvenus sur l'un ou l'autre. Si l'application t'est utile, tu peux aussi soutenir le projet sur [blablalinux.be/soutenir](https://blablalinux.be/soutenir/).

## Licence

GardeTicket est un logiciel libre distribué sous licence **GNU AGPL v3**.

---

> **Auteur** : ce guide est proposé par **Amaury alias BlablaLinux**. Retrouvez tous mes services sur [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).
