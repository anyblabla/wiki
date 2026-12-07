---
title: >-
  Déployer un runner distant PeerTube dans un conteneur LXC Debian 13 sur
  Proxmox
description: >-
  Déployer un encodeur distant PeerTube v9 (transcodage FFmpeg et transcription
  Whisper) dans un conteneur LXC Debian 13 sur Proxmox, avec pare-feu, réseau
  100 % local et mise à jour automatique.
published: true
date: '2026-12-07T23:42:19.076Z'
tags:
  - peertube
  - runner
  - debian 13
  - lxc
  - proxmox
  - transcodage
  - whisper
  - ffmpeg
editor: markdown
dateCreated: '2026-12-07T23:42:19.076Z'
---

Déporter le transcodage vidéo (FFmpeg), la génération des storyboards et la transcription automatique (Whisper) vers un ou plusieurs conteneurs LXC dédiés permet de soulager complètement le serveur principal **PeerTube**. Ce dernier reste ainsi léger et disponible pour servir l'interface web, la fédération et le streaming.

Ce guide détaille la mise en place complète d'un **PeerTube Runner** natif dans un conteneur **LXC Debian 13 (Trixie)** sous **Proxmox VE**, communiquant en réseau local derrière **Nginx Proxy Manager** et **AdGuard Home**.

---

## Prérequis et architecture

* **Instance principale :** PeerTube v9 fonctionnel (dans cet exemple, hébergé sous Docker sur `https://peertube.blablalinux.be`).
* **Reverse Proxy :** Nginx Proxy Manager (`192.168.2.210`) avec prise en charge des WebSockets activée.
* **DNS local :** Une réécriture DNS sur AdGuard Home faisant pointer le domaine PeerTube vers l'IP locale du reverse proxy (`192.168.2.210`) afin que les transferts vidéo restent en 100 % LAN.
* **Conteneur LXC cible :** Debian 13 (Trixie) non privilégié, dimensionné selon la puissance souhaitée (par exemple : **4 vCPU**, **4 Go de RAM**, **20 Go de disque**).

---

## 1. Préparer le système et installer les dépendances

Connecte-toi en `root` sur le nouveau conteneur LXC Debian 13, mets à jour le système et installe les paquets nécessaires (`ffmpeg`, `sudo`, `pipx`, etc.) :

```bash
apt update && apt upgrade -y
apt install -y curl ffmpeg ca-certificates gnupg sudo pipx
```

### Installer Node.js 22 (LTS)

PeerTube Runner nécessite Node.js 22 ou supérieur. Installe-le depuis le dépôt officiel NodeSource :

```bash
curl -fsSL [https://deb.nodesource.com/setup_22.x](https://deb.nodesource.com/setup_22.x) | bash -
apt install -y nodejs
```

Vérifie les versions installées :

```bash
node -v
ffmpeg -version
```

### Installer Whisper pour la transcription automatique

Pour déporter également la génération des sous-titres (`whisper-ctranslate2`), installe le paquet globalement via `pipx` :

```bash
PIPX_HOME=/opt/pipx PIPX_BIN_DIR=/usr/local/bin pipx install whisper-ctranslate2
```

### Installer PeerTube Runner

Installe le paquet officiel `@peertube/peertube-runner` globalement avec `npm` :

```bash
npm install -g @peertube/peertube-runner
```

---

## 2. Créer l'utilisateur dédié et le service Systemd

Pour des raisons de sécurité, le runner tourne sous un compte système dédié sans privilèges `root`. Crée l'utilisateur `prunner` et son répertoire de travail `/srv/prunner` :

```bash
useradd -m -d /srv/prunner -s /bin/bash prunner
```

Crée ensuite le fichier de service `/etc/systemd/system/prunner.service` :

```bash
cat << 'EOF' > /etc/systemd/system/prunner.service
[Unit]
Description=PeerTube runner daemon
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=prunner
Group=prunner
ExecStart=/usr/bin/peertube-runner server
WorkingDirectory=/srv/prunner
SyslogIdentifier=prunner
Restart=always
RestartSec=10

# Sécurité
ProtectSystem=full
PrivateDevices=false
NoNewPrivileges=true
ProtectHome=true
CapabilityBoundingSet=~CAP_SYS_ADMIN

[Install]
WantedBy=multi-user.target
EOF
```

Recharge systemd, active le service au démarrage et lance-le **avant** d'enregistrer le runner (le démon doit être actif pour créer son socket local) :

```bash
systemctl daemon-reload
systemctl enable --now prunner.service
systemctl status prunner.service --no-pager
```

---

## 3. Configurer PeerTube et enregistrer le runner

### Activer les runners distants dans l'interface web

Connecte-toi avec ton compte administrateur sur ton instance PeerTube et active la délégation des tâches dans **Administration → Paramètres → Configuration** :

1. **Général :** coche **Permettre aux encodeurs distants de générer des storyboards** et **Activer les runners distants pour la transcription**, puis clique sur **Enregistrer**.
2. **VOD :** coche **Activer les encodeurs distants pour le transcodage de la VOD** (ainsi que pour le Studio vidéo si utilisé), puis clique sur **Enregistrer**.
3. **Direct :** coche **Activer les encodeurs distants pour le transcodage des flux en direct** si tu fais du streaming live.

### Générer un jeton d'inscription

1. Va dans **Administration → Paramètres → Runners → Jetons d'inscription**.
2. Clique sur **Générer un jeton** et copie la chaîne générée (format `ptrrt-...`). Un même jeton reste valide sans limite de temps et peut servir pour plusieurs runners.

### Enregistrer le LXC auprès de l'instance

Sur le terminal de ton LXC, lance la commande d'enregistrement avec l'utilisateur `prunner` en adaptant l'URL, le jeton et le nom du runner :

```bash
sudo -u prunner peertube-runner register \
  --url [https://peertube.blablalinux.be](https://peertube.blablalinux.be) \
  --registration-token ptrrt-VOTRE-JETON-ICI \
  --runner-name "peertube-runner-lxc"
```

Le terminal affiche `PeerTube instance registered`. Ton LXC apparaît immédiatement en ligne dans **Administration → Paramètres → Runners → Encodeurs distants**.

---

## 4. Ajuster la configuration (`config.toml`)

Au premier démarrage, le service génère son fichier de configuration dans `/srv/prunner/.config/peertube-runner-nodejs/default/config.toml`. Tu peux adapter le nombre de tâches parallèles et de threads CPU selon les ressources allouées à ton LXC (ici pour 4 vCPU) :

```toml
[jobs]
concurrency = 2

[ffmpeg]
threads = 2
nice = 20

[transcription]
engine = "whisper-ctranslate2"
model = "small"

[[registeredInstances]]
url = "[https://peertube.blablalinux.be](https://peertube.blablalinux.be)"
runnerToken = "ptrt-..."
runnerName = "peertube-runner-lxc"
```

*(Note : lors de la toute première transcription, `whisper-ctranslate2` télécharge automatiquement le modèle `small` (~460 Mo) dans `/srv/prunner/.cache/`).*

Après toute modification du fichier `config.toml`, redémarre le démon :

```bash
systemctl restart prunner.service
```

---

## 5. Réseau, Reverse Proxy et Pare-feu

### Vérifier le trajet 100 % LAN

Le runner télécharge les fichiers sources bruts et renvoie les vidéos encodées via l'URL HTTPS enregistrée. Vérifie que le conteneur résout bien ton domaine vers l'IP locale de Nginx Proxy Manager (via AdGuard Home) afin d'éviter tout rebond par ton routeur :

```bash
getent hosts peertube.blablalinux.be
```

La commande doit retourner l'adresse IP locale de ton reverse proxy (ex. `192.168.2.210`).

### Règles Nginx Proxy Manager

Sur l'hôte proxy de ton instance PeerTube dans Nginx Proxy Manager, assure-toi que l'option **Prise en charge de WebSockets** est activée et que la configuration avancée autorise les gros transferts sans timeout :

```nginx
proxy_request_buffering off;
proxy_buffering off;
client_max_body_size 0;
proxy_connect_timeout 600s;
proxy_send_timeout 600s;
proxy_read_timeout 86400s;
send_timeout 600s;
```

### Règles de pare-feu du LXC

Le runner fonctionne uniquement en mode client (connexions sortantes) et n'ouvre **aucun port réseau entrant** :

* **Trafic entrant (`IN`) :** tout bloquer par défaut (`DROP`), en n'autorisant que le **port SSH (TCP 22)** depuis ton réseau local ou ton VPN WireGuard (et éventuellement ICMP pour la supervision Uptime Kuma).
* **Trafic sortant (`OUT`) :** tout autoriser (`ACCEPT`) pour permettre les connexions HTTPS (`TCP 443`) vers ton reverse proxy et les mises à jour.

---

## 6. Automatiser les mises à jour (Script Bash)

Pour maintenir `@peertube/peertube-runner` et `whisper-ctranslate2` à jour sans interrompre un encodage en cours, crée le script idempotent `/root/scripts/update-runner.sh` :

```bash
mkdir -p /root/scripts
cat << 'EOF' > /root/scripts/update-runner.sh
#!/usr/bin/env bash
set -euo pipefail

export PIPX_HOME="/opt/pipx"
export PIPX_BIN_DIR="/usr/local/bin"
SERVICE_NAME="prunner.service"
LOG_TAG="update-peertube-runner"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1"
    logger -t "$LOG_TAG" "$1"
}

if [[ $EUID -ne 0 ]]; then
    echo "Erreur : ce script doit être exécuté en tant que root." >&2
    exit 1
fi

NEED_RESTART=false

# 1. Mise à jour de @peertube/peertube-runner
log "Vérification des mises à jour pour @peertube/peertube-runner..."
CURRENT_RUNNER_VER=$(npm list -g @peertube/peertube-runner --depth=0 2>/dev/null | awk -F'@' '/peertube-runner/ {print $NF}' || echo "none")
LATEST_RUNNER_VER=$(npm view @peertube/peertube-runner version 2>/dev/null || echo "")

if [[ -n "$LATEST_RUNNER_VER" && "$CURRENT_RUNNER_VER" != "$LATEST_RUNNER_VER" ]]; then
    log "Mise à jour de @peertube/peertube-runner : $CURRENT_RUNNER_VER ->$LATEST_RUNNER_VER"
    npm install -g @peertube/peertube-runner@latest --no-fund --no-audit
    NEED_RESTART=true
else
    log "@peertube/peertube-runner est déjà à jour (version : $CURRENT_RUNNER_VER)."
fi

# 2. Mise à jour de whisper-ctranslate2
if command -v pipx >/dev/null 2>&1; then
    log "Vérification des mises à jour pour whisper-ctranslate2..."
    BEFORE_WHISPER=$(whisper-ctranslate2 --version 2>/dev/null || echo "unknown")
    pipx upgrade whisper-ctranslate2 --quiet
    AFTER_WHISPER=$(whisper-ctranslate2 --version 2>/dev/null || echo "unknown")

    if [[ "$BEFORE_WHISPER" != "$AFTER_WHISPER" ]]; then
        log "Mise à jour de whisper-ctranslate2 : $BEFORE_WHISPER ->$AFTER_WHISPER"
        NEED_RESTART=true
    else
        log "whisper-ctranslate2 est déjà à jour ($AFTER_WHISPER)."
    fi
fi

# 3. Redémarrage conditionnel après fin des tâches en cours
if [[ "$NEED_RESTART" == true ]]; then
    while pgrep -u prunner -x "ffmpeg|whisper-ctranslate2" >/dev/null 2>&1; do
        log "Tâche en cours, attente de 30s avant redémarrage..."
        sleep 30
    done

    log "Redémarrage de $SERVICE_NAME..."
    systemctl restart "$SERVICE_NAME"
    log "$SERVICE_NAME redémarré avec succès."
elif ! systemctl is-active --quiet "$SERVICE_NAME"; then
    log "$SERVICE_NAME était arrêté, démarrage en cours..."
    systemctl start "$SERVICE_NAME"
else
    log "Aucune mise à jour appliquée, aucun redémarrage nécessaire."
fi
EOF
chmod +x /root/scripts/update-runner.sh
```

Planifie son exécution hebdomadaire dans la crontab (par exemple chaque samedi à 12h00) :

```bash
(crontab -l 2>/dev/null; echo "0 12 * * 6 /root/scripts/update-runner.sh >> /var/log/update-runner.log 2>&1") | crontab -
```

---

## 7. Déployer d'autres runners par clonage sur Proxmox

Il n'y a aucune limite au nombre de runners connectés à une instance PeerTube. Pour ajouter un second runner sur un autre nœud de ton cluster Proxmox (par exemple en clonant le conteneur `187` vers un conteneur `189` sur le nœud `pvenocl4`) :

1. **Cloner le conteneur depuis le nœud Proxmox source :**

```bash
pct stop 187
pct clone 187 189 --full --hostname peertube-runner-2 --target pvenocl4
pct set 189 --net0 name=eth0,bridge=vmbr0,ip=192.168.2.126/24,gw=192.168.2.1,firewall=1
pct start 187
pct start 189
```

2. **Réinitialiser l'identité du clone et l'enregistrer sous un nouveau nom :**

Dans le terminal du nouveau LXC (`189`), supprime l'ancienne configuration contenant le jeton du premier runner, régénère l'identifiant machine et enregistre ce second nœud :

```bash
systemctl stop prunner.service
rm -f /srv/prunner/.config/peertube-runner-nodejs/default/config.toml
rm -rf /srv/prunner/.cache/peertube-runner-nodejs/default/transcoding/*
truncate -s 0 /etc/machine-id
systemd-machine-id-setup
rm -f /etc/ssh/ssh_host_* && dpkg-reconfigure openssh-server

systemctl start prunner.service
sleep 2
sudo -u prunner peertube-runner register \
  --url [https://peertube.blablalinux.be](https://peertube.blablalinux.be) \
  --registration-token ptrrt-VOTRE-JETON-ICI \
  --runner-name "peertube-runner-lxc-2"
```

---

> **Auteur** : ce guide est proposé par **Amaury aka BlablaLinux**. Retrouvez tous mes services sur [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).
