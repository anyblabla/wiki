---
title: Installer Pixelfed avec Docker et stockage S3 (MinIO / SILO)
description: >-
  Déployer et maintenir Pixelfed sur un LXC Debian 13 avec
  jippi/docker-pixelfed, S3, SMTP, Nginx Proxy Manager et supervision.
published: true
date: '2026-12-26T20:52:56.087Z'
tags:
  - pixelfed
  - docker
  - docker compose
  - debian
  - debian 13
  - lxc
  - s3
  - minio
  - silo
  - nginx proxy manager
  - fediverse
  - auto hébergement
editor: markdown
dateCreated: '2026-12-26T19:15:01.750Z'
---

Ce guide complet explique comment déployer **Pixelfed** de zéro avec l'image **`jippi/docker-pixelfed`**, en partant d'un simple conteneur **LXC Debian 13** où **Docker** et **Docker Compose** sont déjà installés.

À la fin de ce pas à pas, vous aurez une instance fonctionnelle, fermée et sur invitation uniquement, avec :
- l'envoi d'e-mails via **SMTP Gmail** ;
- le support **photo et vidéo** ;
- le stockage distant des médias sur **S3 (MinIO ou SILO)** ;
- le reverse proxy **Nginx Proxy Manager** (avec la coche verte de vérification **Mastodon**) ;
- la surveillance des mises à jour via **Watchtower** en mode notification seule ;
- le monitoring avec **Uptime Kuma** ;
- un pense-bête prêt à l'emploi pour les futures mises à niveau.

---

## Valeurs à remplacer tout au long du guide

Avant de commencer, repérez les valeurs d'exemple utilisées dans cette page et remplacez-les par les vôtres :

| Valeur d'exemple | À remplacer par |
| :--- | :--- |
| `pixelfed.domaine.tld` | Le nom de domaine public de votre instance Pixelfed |
| `mastodon.domaine.tld` | Le nom de domaine de votre instance Mastodon |
| `minio.domaine.tld` | L'URL publique de votre API S3 (MinIO ou SILO) |
| `minio-ui.domaine.tld` | L'URL de l'interface web de gestion MinIO / SILO |
| `192.168.X.10` | L'IP locale de votre LXC `docker-pixelfed` |
| `192.168.X.20` | L'IP locale de votre serveur MinIO / SILO (port API `9000`) |
| `192.168.X.30` | L'IP locale de votre serveur Gotify (port `8080`) |
| `votre-utilisateur` | Votre identifiant (pseudo) sur Pixelfed et Mastodon |
| `pixelfed-storage` | Le nom de votre bucket S3 |
| `VOTRE_ACCESS_KEY` / `VOTRE_SECRET_KEY` | Vos clés API S3 dédiées |
| `votre-adresse@gmail.com` | Votre adresse Gmail d'envoi SMTP |
| `VOTRE_MOT_DE_PASSE_APPLICATION` | Votre mot de passe d'application Google (16 caractères, sans espaces) |
| `VOTRE_TOKEN_GOTIFY` | Le jeton de votre application Gotify |
| `VOTRE_MOT_DE_PASSE_DB` / `VOTRE_MOT_DE_PASSE_ROOT_DB` | Vos mots de passe MariaDB |

---

## Prérequis

- Un conteneur **LXC Debian 13** avec **Docker** et **Docker Compose** installés et fonctionnels.
- Un enregistrement DNS qui fait pointer `pixelfed.domaine.tld` vers votre serveur **Nginx Proxy Manager**.
- Un serveur de stockage objet compatible S3 (**MinIO** ou **SILO**) accessible en HTTPS.
- Un compte **Gmail** avec la validation en deux étapes activée (ou un autre relais SMTP).
- *(Optionnel)* **Mastodon** (pour vérifier votre lien), **Gotify** et **Uptime Kuma** (pour les alertes et la supervision).

---

## 1. Préparer le LXC et récupérer la stack `jippi/docker-pixelfed`

Connectez-vous en SSH sur votre LXC Debian 13, puis installez quelques outils utiles (si absents) et récupérez le dépôt officiel **`jippi/docker-pixelfed`**, qui fournit le `docker-compose.yml` et le fichier `.env.example` prêts à l'emploi :

```bash
apt update && apt install -y git curl nano

cd /root
git clone https://github.com/jippi/docker-pixelfed.git pixelfed
cd /root/pixelfed
ls -la
```

Cette stack démarre **5 conteneurs** :
- `web` : l'application web Pixelfed ;
- `worker` : la file de tâches (traitement d'images, vidéos, fédération, envoi d'e-mails) ;
- `cron` : les tâches planifiées ;
- `db` : la base de données MariaDB ;
- `redis` : le cache et les files de messages.

Copiez le fichier d'exemple pour créer votre vrai fichier de configuration (et gardez une sauvegarde) :

```bash
cd /root/pixelfed
cp .env.example .env
cp .env .env.bak
```

> **Note importante sur les versions** : avec `jippi/docker-pixelfed`, les versions des images sont épinglées directement dans `.env` (`DOCKER_APP_RELEASE`, `DB_VERSION`, `DOCKER_REDIS_VERSION`). Cela évite qu'une mise à jour automatique ne casse la base de données. Pensez à vérifier ces valeurs face à votre `.env` réel (par exemple sur la branche `v0.15.2-apache-8.4-bookworm`).

---

## 2. Préparer le bucket S3 sur MinIO / SILO

Pour éviter que les photos et vidéos ne remplissent le disque de votre LXC, nous allons tout envoyer vers un bucket S3 distant.

1. Ouvrez l'interface web de MinIO / SILO (`https://minio-ui.domaine.tld`).
2. Créez un nouveau bucket nommé **`pixelfed-storage`**.
3. Configurez une **politique d'accès anonyme en lecture seule (`readonly`)** sur `*`. Cela permet aux visiteurs et aux autres serveurs du Fediverse d'afficher les médias, tout en bloquant l'écriture et la suppression pour tout le monde sauf Pixelfed.
   Si vous préférez saisir une politique personnalisée au format JSON :
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": { "AWS": ["*"] },
         "Action": ["s3:GetObject"],
         "Resource": ["arn:aws:s3:::pixelfed-storage/*"]
       }
     ]
   }
   ```
   Dans l'interface SILO, le bucket affichera **`Access: CUSTOM`**.
4. Dans **Access Keys → Create access key**, créez une paire de clés dédiée (par exemple nommée `pixelfed-storage`). Notez bien :
   - **Endpoint API** : `https://minio.domaine.tld`
   - **Access Key** : `VOTRE_ACCESS_KEY`
   - **Secret Key** : `VOTRE_SECRET_KEY`
   - **Région** : `us-east-1`
   - **Signature** : `s3v4`

> **Attention à la casse** : une seule erreur de caractère dans la clé secrète (par exemple `l` minuscule au lieu de `L` majuscule ou `1`) déclenchera une erreur `SignatureDoesNotMatch`.

---

## 3. Préparer le mot de passe d'application Gmail (SMTP)

Pixelfed a besoin d'un serveur mail pour envoyer les invitations et les liens de confirmation.

1. Connectez-vous aux paramètres de sécurité de votre compte Google.
2. Vérifiez que la **Validation en deux étapes** est bien activée.
3. Recherchez **Mots de passe des applications**, créez-en un nommé `Pixelfed`.
4. Copiez les 16 caractères affichés **sans espaces** (`VOTRE_MOT_DE_PASSE_APPLICATION`).

---

## 4. Configurer le fichier `.env`

Ouvrez `/root/pixelfed/.env` avec `nano /root/pixelfed/.env` et adaptez les sections ci-dessous en conservant la structure fournie par le `.env.example` du dépôt `jippi/docker-pixelfed`.

### Versions et noms des conteneurs

Vérifiez la dernière release disponible sur `https://github.com/jippi/docker-pixelfed/releases` et adaptez si besoin (ici à titre d'exemple pour la série `v0.15.2`) :

```env
DOCKER_APP_RELEASE="v0.15.2"
DB_VERSION="11.6"
DOCKER_REDIS_VERSION="7.4.2"

# Désactiver les migrations auto pour garder le contrôle lors des mises à niveau
DB_APPLY_NEW_MIGRATIONS_AUTOMATICALLY="false"
```

### Domaine et informations générales

```env
APP_NAME="Pixelfed"
APP_ENV="production"
APP_DEBUG="false"
APP_URL="https://pixelfed.domaine.tld"
APP_DOMAIN="pixelfed.domaine.tld"
ADMIN_DOMAIN="pixelfed.domaine.tld"
SESSION_DOMAIN="pixelfed.domaine.tld"
APP_TIMEZONE="Europe/Brussels"
APP_LOCALE="fr"
```

*(Vérifiez aussi la variable de confiance envers le reverse proxy présente dans le `.env.example` de votre version, par exemple `TRUST_PROXIES="*"`, afin que Pixelfed génère bien des liens en `https://` derrière Nginx Proxy Manager.)*

### Base de données et Redis

Définissez vos propres mots de passe robustes :

```env
DB_CONNECTION="mysql"
DB_HOST="db"
DB_PORT="3306"
DB_DATABASE="pixelfed"
DB_USERNAME="pixelfed"
DB_PASSWORD="VOTRE_MOT_DE_PASSE_DB"
MYSQL_ROOT_PASSWORD="VOTRE_MOT_DE_PASSE_ROOT_DB"
```

*(Laissez les paramètres Redis par défaut du `.env.example` qui pointent vers le conteneur `redis`.)*

### Limite mémoire d'Horizon (worker)

Dans le `.env.example` de `jippi/docker-pixelfed`, les limites mémoire d'Horizon sont souvent commentées à `64` Mo par défaut, ce qui peut provoquer des redémarrages en boucle (`Memory limit exceeded`) sur les jobs de fédération ou de médias :

```env
HORIZON_MEMORY_LIMIT="512"
HORIZON_SUPERVISOR_MEMORY="512"
```

Ajustez à `256` sur un LXC très contraint ou à `768`/`1024` uniquement si vous constatez encore des coupures mémoire.

### Inscriptions fermées (sur invitation) et Fediverse

```env
OPEN_REGISTRATION="false"
ENFORCE_EMAIL_VERIFICATION="true"
ACTIVITY_PUB="true"
AP_REMOTE_FOLLOW="true"
AP_INBOX="true"
AP_OUTBOX="true"
AP_SHAREDINBOX="true"
```

### Envoi des e-mails (SMTP Gmail)

```env
MAIL_DRIVER="smtp"
MAIL_MAILER="smtp"
MAIL_HOST="smtp.gmail.com"
MAIL_PORT="587"
MAIL_USERNAME="votre-adresse@gmail.com"
MAIL_PASSWORD="VOTRE_MOT_DE_PASSE_APPLICATION"
MAIL_ENCRYPTION="tls"
MAIL_FROM_ADDRESS="votre-adresse@gmail.com"
MAIL_FROM_NAME="Pixelfed"
```

### Médias et support vidéo

Activez la prise en charge des images et des vidéos selon les variables proposées par votre `.env.example` (les noms exacts peuvent varier légèrement d'une version à l'autre) :

```env
IMAGE_DRIVER="imagick"
MAX_PHOTO_SIZE="15000"
MEDIA_TYPES="image/jpeg,image/png,image/gif,image/webp,video/mp4,video/webm"
```

*(Si votre `.env.example` contient des options dédiées à la vidéo comme la taille maximale ou le transcodage, ajustez-les à votre besoin et à la puissance de votre LXC.)*

### Stockage distant S3 (MinIO / SILO)

```env
PF_ENABLE_CLOUD="true"
FILESYSTEM_DRIVER="s3"
FILESYSTEM_CLOUD="s3"

AWS_ACCESS_KEY_ID="VOTRE_ACCESS_KEY"
AWS_SECRET_ACCESS_KEY="VOTRE_SECRET_KEY"
AWS_DEFAULT_REGION="us-east-1"
AWS_BUCKET="pixelfed-storage"
AWS_URL="https://minio.domaine.tld/pixelfed-storage"
AWS_ENDPOINT="https://minio.domaine.tld"
AWS_USE_PATH_STYLE_ENDPOINT="true"
```

---

## 5. Vérifier le `docker-compose.yml` et lancer Pixelfed

Avant le premier démarrage, ouvrez `/root/pixelfed/docker-compose.yml` pour vérifier deux points :
1. **Le port exposé** par le service `web` : comme Nginx Proxy Manager tourne souvent sur un autre LXC, vérifiez que le port de `web` (généralement `8080`) est bien accessible sur l'IP locale du LXC (`192.168.X.10:8080`) et non bloqué sur `127.0.0.1` uniquement.
2. **Le nom des conteneurs** : selon votre `COMPOSE_PROJECT_NAME` ou la configuration de `docker-compose.yml`, repérez les noms exacts de vos 5 conteneurs (exemple générique : `pixelfed.domaine.tld-web` ; exemple réel : `pixelfed.blablalinux.be-web`, `pixelfed.blablalinux.be-worker`, `pixelfed.blablalinux.be-cron`, `pixelfed.blablalinux.be-db`, `pixelfed.blablalinux.be-redis`). Ils vous serviront pour Watchtower.

### Générer la clé de l'application (`APP_KEY`) et démarrer

1. Générez une clé unique si le champ `APP_KEY` est encore vide dans `.env` :
   ```bash
   cd /root/pixelfed
   docker compose run --rm web php artisan key:generate --show
   ```
   Copiez la clé affichée (`base64:...`) dans la ligne `APP_KEY="..."` de `/root/pixelfed/.env`.
2. Téléchargez les images et démarrez les conteneurs :
   ```bash
   cd /root/pixelfed
   docker compose pull
   docker compose up -d
   docker compose ps
   ```
   Attendez que `db`, `redis` et `web` soient bien en état `running` (et `healthy` si un healthcheck est défini).
3. Lancez les migrations de base de données, les liens de stockage et le cache Laravel :
   ```bash
   docker compose exec web php artisan migrate --force
   docker compose exec web php artisan storage:link
   docker compose exec web php artisan config:clear
   docker compose exec web php artisan config:cache
   docker compose exec web php artisan route:cache
   docker compose exec web php artisan view:cache
   ```
   *(L'entrypoint gère déjà une partie de ces étapes au premier démarrage ; si votre instance demande les clés OAuth/Passport, lancez aussi `docker compose exec web php artisan passport:keys`.)*
4. Créez votre compte administrateur :
   ```bash
   docker compose exec web php artisan user:create
   ```
   Répondez aux questions affichées (nom, identifiant `votre-utilisateur`, e-mail, mot de passe), puis validez l'adresse e-mail et donnez les droits administrateur (`yes`).

---

## 6. Configurer Nginx Proxy Manager (et la vérification Mastodon)

Dans **Nginx Proxy Manager**, créez un nouveau **Proxy Host** pour `pixelfed.domaine.tld`.

### Onglet `Details`

- **Domain Names** : `pixelfed.domaine.tld`
- **Scheme** : `http`
- **Forward Hostname / IP** : `192.168.X.10` (IP locale du LXC Pixelfed)
- **Forward Port** : `8080` (ou le port exposé par le conteneur `web` dans votre `docker-compose.yml`)
- **Cache Assets** : désactivé
- **Block Common Exploits** : activé
- **Websockets Support** : activé

### Onglet `SSL`

- **SSL Certificate** : sélectionnez votre certificat Let's Encrypt / Wildcard
- **Force SSL** : activé
- **HTTP/2 Support** : activé
- **HSTS Enabled** : activé
- **HSTS Subdomains** : activé (si vous l'utilisez sur votre domaine)

### Onglet `Advanced`

Collez ce bloc complet. Il gère la compression `gzip`, la taille maximale d'upload (`500M` pour les vidéos), les timeouts longs, le masquage de `X-Powered-By`, et ajoute l'en-tête HTTP `Link` avec `rel="me"` sur votre profil pour obtenir la **coche verte sur Mastodon** :

```nginx
gzip on;
gzip_min_length 1000;
gzip_disable "msie6";
gzip_vary on;
gzip_proxied any;
gzip_comp_level 6;
gzip_buffers 16 8k;
gzip_http_version 1.1;
gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
client_body_buffer_size 512k;
client_max_body_size 500M;
proxy_read_timeout 300s;
proxy_send_timeout 300s;
proxy_hide_header X-Powered-By;
location = /votre-utilisateur {
    add_header Link '<https://mastodon.domaine.tld/@votre-utilisateur>; rel="me"' always;
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    include conf.d/include/proxy.conf;
}
```

> **Pourquoi un bloc `location = /votre-utilisateur` ?**
> Nginx n'hérite pas d'un `add_header` placé en dehors si le bloc `location / {}` généré par NPM contient déjà un `add_header` (comme `Strict-Transport-Security` ou `x-served-by`). En plaçant `add_header Link` dans un bloc `location` dédié, l'en-tête est bien envoyé. La ligne `Strict-Transport-Security` est répétée à l'intérieur pour ne pas perdre le HSTS sur cette URL précise.
>
> *(Si vous n'utilisez pas la vérification Mastodon, retirez simplement tout le bloc `location = /votre-utilisateur { ... }`.)*

Cliquez sur **Save**, puis ouvrez `https://pixelfed.domaine.tld` dans votre navigateur pour vérifier que la page s'affiche correctement en HTTPS.

---

## 7. Synchroniser et tester le stockage S3 dans Pixelfed

Pixelfed stocke une partie des paramètres actifs dans la table `config_cache` de la base de données. Même si `.env` est correct, il est recommandé d'aligner `config_cache` (uniquement si vous avez dû corriger vos clés après le premier démarrage) puis de faire un test réel d'écriture / lecture / suppression.

### Mettre à jour `config_cache` (si nécessaire)

```bash
cd /root/pixelfed

docker compose exec web php artisan tinker --execute='
\DB::table("config_cache")->updateOrInsert(
  ["k" => "filesystems.disks.s3.key"],
  ["v" => encrypt("VOTRE_ACCESS_KEY"), "updated_at" => now()]
);
\DB::table("config_cache")->updateOrInsert(
  ["k" => "filesystems.disks.s3.secret"],
  ["v" => encrypt("VOTRE_SECRET_KEY"), "updated_at" => now()]
);
\DB::table("config_cache")->updateOrInsert(
  ["k" => "filesystems.disks.s3.use_path_style_endpoint"],
  ["v" => "1", "updated_at" => now()]
);
\DB::table("config_cache")->updateOrInsert(
  ["k" => "pixelfed.cloud_storage"],
  ["v" => "1", "updated_at" => now()]
);
\Illuminate\Support\Facades\Cache::flush();
'

docker compose up -d --force-recreate web worker cron
docker compose exec web php artisan config:clear
docker compose exec web php artisan config:cache
```

### Tester la connexion S3

```bash
docker compose exec web php artisan tinker --execute='
$testFile = "pixelfed-s3-check.txt";
$disk = \Illuminate\Support\Facades\Storage::disk("s3");
$put = $disk->put($testFile, "ok", "public");
$exists = $disk->exists($testFile);
$url = $disk->url($testFile);
$deleted = $disk->delete($testFile);
dump([
  "s3_put" => $put,
  "s3_exists" => $exists,
  "s3_url" => $url,
  "s3_deleted" => $deleted,
]);
'
```

Résultat attendu : `s3_put => true`, `s3_exists => true`, `s3_deleted => true` et `s3_url => "https://minio.domaine.tld/pixelfed-storage/pixelfed-s3-check.txt"`.

### Dépannage rapide (`SignatureDoesNotMatch`)

Si le test renvoie `SignatureDoesNotMatch`, vous pouvez tester en direct sur l'IP locale de MinIO / SILO pour écarter Nginx Proxy Manager :

```bash
docker compose exec web php artisan tinker --execute='
$base = config("filesystems.disks.s3");
$s3Direct = \Illuminate\Support\Facades\Storage::build(array_merge($base, [
  "driver" => "s3",
  "endpoint" => "http://192.168.X.20:9000",
  "url" => "http://192.168.X.20:9000/pixelfed-storage",
]));
try {
  dump([
    "direct_put" => $s3Direct->put("pixelfed-s3-check.txt", "ok", "public"),
    "direct_del" => $s3Direct->delete("pixelfed-s3-check.txt"),
  ]);
} catch (\Throwable $e) {
  dump(["direct_err" => $e->getMessage()]);
}
'
```

Si l'erreur persiste en direct, Nginx n'est pas en cause : revérifiez caractère par caractère votre **Access Key** et votre **Secret Key** dans MinIO / SILO (attention aux `l`, `L` et `1`).

---

## 8. Rendre l'instance utilisable et valider le fonctionnement

### Personnalisation et sécurité dans l'interface admin

Connectez-vous avec votre compte administrateur sur `https://pixelfed.domaine.tld`, puis ouvrez le panneau d'administration :
1. **Charte graphique (Branding)** : définissez le nom, la description, le logo, la bannière et les couleurs de votre instance.
2. **Inscriptions et invitations** : vérifiez que les inscriptions publiques sont bien fermées et que vous pouvez générer des liens d'invitation pour vos proches/membres.
3. **Règles de modération** : rédigez les règles et la page À propos de votre instance.
4. **Support vidéo** : vérifiez dans les réglages média que la publication vidéo est bien active et cohérente avec vos limites de taille.
5. **Profil utilisateur** : renseignez votre **Nom**, votre **Site web** et votre **Présentation** (attention : limitée à **125 caractères**). Grâce à l'en-tête Nginx `Link`, vous n'avez pas besoin de gaspiller des caractères pour y coller votre URL Mastodon.

### Valider le lien vérifié sur Mastodon

1. Vérifiez que NPM renvoie bien l'en-tête `Link` :
   ```bash
   curl -sI https://pixelfed.domaine.tld/votre-utilisateur | grep -i '^link:'
   ```
   Résultat attendu :
   ```text
   link: <https://mastodon.domaine.tld/@votre-utilisateur>; rel="me"
   ```
2. Sur Mastodon (`https://mastodon.domaine.tld/profile/edit`), ajoutez un champ personnalisé :
   - **Libellé** : `Pixelfed`
   - **URL** : `https://pixelfed.domaine.tld/votre-utilisateur`
3. Cliquez sur **Terminé**. Si la coche verte met du temps à apparaître (cache côté Mastodon), ajoutez un `/` à la fin de l'URL, enregistrez, puis remettez l'URL exacte et enregistrez à nouveau.

### Tester une vraie publication

1. Publiez une image (ou une courte vidéo `.mp4`) sur `https://pixelfed.domaine.tld`.
2. Ouvrez **MinIO / SILO → Object Browser → `pixelfed-storage`** : vous devez voir apparaître 2 fichiers dans `public/m/_v2/...` (l'image principale et sa miniature `_thumb.jpg`).
3. Ouvrez votre profil Pixelfed dans une fenêtre de **navigation privée** et vérifiez que l'image se charge bien.
4. Une fois tout validé, vous pouvez supprimer la sauvegarde temporaire de votre `.env` :
   ```bash
   rm -f /root/pixelfed/.env.bak
   ```

---

## 9. Surveiller les mises à jour avec Watchtower (mode `MONITOR_ONLY`)

Parce que `jippi/docker-pixelfed` épingle les versions dans `.env` et nécessite parfois des migrations de base de données manuelles, **ne laissez pas Watchtower mettre à jour les conteneurs tout seul**. Utilisez-le uniquement pour recevoir une alerte Gotify lorsqu'une image est reconstruite.

Créez par exemple `/root/watchtower/docker-compose.yml` :

```yaml
services:
  watchtower:
    image: nickfedor/watchtower:latest
    container_name: watchtower
    restart: always
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      # Mode notification seule (aucune mise à jour automatique)
      # Notification via IP locale directe pour éviter les erreurs NPM/Loopback DNS
      - WATCHTOWER_NOTIFICATION_URL=gotify://192.168.X.30:8080/VOTRE_TOKEN_GOTIFY?disabletls=yes
      - WATCHTOWER_NO_STARTUP_MESSAGE=false
      - TZ=Europe/Brussels
      - WATCHTOWER_CLEANUP=true
      - WATCHTOWER_SCHEDULE=0 20 17 ? * 6
      - WATCHTOWER_MONITOR_ONLY=true
      # Décommenter (et adapter les noms) si WATCHTOWER_MONITOR_ONLY est désactivé un jour :
      # - WATCHTOWER_DISABLE_CONTAINERS=pixelfed.domaine.tld-web pixelfed.domaine.tld-worker pixelfed.domaine.tld-cron pixelfed.domaine.tld-db pixelfed.domaine.tld-redis
      - WATCHTOWER_TIMEOUT=30s
      - WATCHTOWER_NOTIFICATIONS_HOSTNAME=Pixelfed
```

Lancez-le avec `docker compose up -d`, puis vérifiez que vous recevez bien le message de démarrage dans Gotify et que `docker logs watchtower` indique le mode `monitor_only`.

> **Astuce** : Watchtower ne signale que les mises à jour d'un *même* tag (correctifs de sécurité). Pour suivre la sortie de nouvelles versions (`v0.15.3`, etc.), abonnez-vous au flux RSS des releases sur `https://github.com/jippi/docker-pixelfed/releases`.

---

## 10. Configurer la sonde Uptime Kuma

Créez une sonde **HTTP(s)** pour vérifier en une fois le DNS, Nginx Proxy Manager, le certificat SSL et le conteneur web :

- **Monitor Type** : `HTTP(s)`
- **Friendly Name** : `Pixelfed`
- **URL** : `https://pixelfed.domaine.tld`
- **Heartbeat Interval** : `60` secondes
- **Retries** : `2` ou `3`
- **Accepted Status Codes** : `200-299`
- **Ignore TLS/SSL error** : décoché
- **Certificate Expiry Notification** : activé
- **Notifications** : sélectionnez Gotify (ou votre canal habituel)

---

## 11. Créer le pense-bête de mise à niveau

Un simple `docker compose pull` ne suffit pas pour mettre à jour cette stack. Créez ce pense-bête directement sur le serveur pour suivre toujours les mêmes étapes propres :

```bash
cat <<'EOF' > /root/pixelfed/pense_bete_maj_pixelfed.txt
====================================================================
  PENSE-BÊTE : MISE À NIVEAU DE PIXELFED (pixelfed.domaine.tld)
  Stack : jippi/docker-pixelfed (versions épinglées dans .env)
====================================================================

1. SAUVEGARDE PRÉALABLE
-----------------------
- Faire un snapshot du LXC docker-pixelfed dans Proxmox (ou un backup PBS).
- Sauvegarder le fichier .env actuel :

    cd /root/pixelfed
    cp .env .env.before-upgrade


2. VÉRIFIER LES NOTES DE VERSION & MODIFIER .env
------------------------------------------------
- Consulter la nouvelle release sur : https://github.com/jippi/docker-pixelfed/releases
- Mettre à jour le tag dans .env (remplacer vX.Y.Z par la nouvelle version) :

    sed -i 's/^DOCKER_APP_RELEASE=.*/DOCKER_APP_RELEASE="vX.Y.Z"/' .env
    grep '^DOCKER_APP_RELEASE=' .env

- (Optionnel, si dottie est installé et que de nouvelles variables apparaissent) :
    dottie update
    dottie validate


3. TÉLÉCHARGER LA NOUVELLE IMAGE & RECRÉER LES CONTENEURS
---------------------------------------------------------
    cd /root/pixelfed
    docker compose pull web worker cron
    docker compose up -d web worker cron
    docker compose ps


4. MIGRATIONS BDD & RAFRAÎCHISSEMENT DES CACHES
-----------------------------------------------
(DB_APPLY_NEW_MIGRATIONS_AUTOMATICALLY est à "false" dans .env)

    docker compose exec web php artisan migrate --force
    docker compose exec web php artisan config:clear
    docker compose exec web php artisan config:cache
    docker compose exec web php artisan route:cache
    docker compose exec web php artisan view:cache


5. VÉRIFICATIONS
----------------
- Vérifier le numéro de version en bas de https://pixelfed.domaine.tld
- Publier un média de test et vérifier qu'il arrive bien dans MinIO / SILO
  (Object Browser -> pixelfed-storage -> public/m/...)
- Vérifier qu'il s'affiche correctement en navigation privée.


6. NETTOYAGE FINAL
------------------
Une fois que tout est validé :

    rm -f /root/pixelfed/.env.before-upgrade
    docker image prune -f

====================================================================
EOF
```

*(Bonus pratique sur votre poste de gestion : si vous utilisez le client MinIO `mc` — ou un alias comme `myminio` — ajoutez ces deux lignes dans votre `~/.bash_aliases` pour suivre le contenu et le poids du bucket :)*

```bash
# --- Espace Pixelfed ---
alias pixelfed-ls='mc ls votre-alias-s3/pixelfed-storage/'
alias pixelfed-du='mc du votre-alias-s3/pixelfed-storage/'
```

---

> **Auteur** : ce guide est proposé par **Amaury aka BlablaLinux**. Retrouvez tous mes services sur [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).
