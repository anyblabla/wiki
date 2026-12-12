---
title: >-
  Déployer un runner distant PeerTube dans un conteneur LXC Debian 13 sur
  Proxmox
description: >-
  Déployer un encodeur distant PeerTube v9 (transcodage FFmpeg et transcription
  Whisper) dans un conteneur LXC Debian 13 sur Proxmox, avec pare-feu, réseau
  100 % local et mise à jour automatique.
published: true
date: '2026-12-12T16:44:16.910Z'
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

Ce guide détaille la mise en place complète d'un **PeerTube Runner** natif dans un conteneur **LXC Debian 13 (Trixie)** sous **Proxmox VE**, communiquant en réseau local derrière un reverse proxy (comme **Nginx Proxy Manager**) et un serveur DNS local (comme **AdGuard Home** ou **Pi-hole**).

---

## Prérequis et architecture

Avant de commencer, voici les éléments utilisés comme exemples dans ce guide et les valeurs que vous devrez adapter à votre infrastructure :

- **Instance principale :** PeerTube v9 fonctionnel (dans les exemples ci-dessous : `https://peertube.exemple.tld` — à remplacer par votre propre domaine).
- **Reverse Proxy :** Nginx Proxy Manager ou équivalent (exemple d'IP locale : `192.168.1.10`) avec prise en charge des WebSockets activée.
- **DNS local (recommandé) :** Une réécriture DNS sur votre serveur DNS local faisant pointer votre domaine PeerTube vers l'IP locale du reverse proxy (`192.168.1.10`) afin que les transferts de fichiers vidéo restent en 100 % LAN sans rebondir par votre routeur.
- **Conteneur LXC cible :** Debian 13 (Trixie) non privilégié, dimensionné selon la puissance souhaitée (par exemple : **4 vCPU**, **4 Go de RAM**, **20 Go de disque**).

---

## 1. Préparer le système et installer les dépendances

Connectez-vous en `root` sur votre nouveau conteneur LXC Debian 13, mettez à jour le système et installez les paquets nécessaires (`ffmpeg`, `sudo`, `pipx`, etc.) :

```bash
apt update && apt upgrade -y
apt install -y curl ffmpeg ca-certificates gnupg sudo pipx
```

### Installer Node.js 22 (LTS)

PeerTube Runner nécessite Node.js 22 ou supérieur. Installez-le depuis le dépôt officiel NodeSource :

```bash
curl -fsSL [https://deb.nodesource.com/setup_22.x](https://deb.nodesource.com/setup_22.x) | bash -
apt install -y nodejs
```

Vérifiez les versions installées :

```bash
node -v
ffmpeg -version
```

### Installer Whisper pour la transcription automatique

Pour déporter également la génération des sous-titres (`whisper-ctranslate2`), installez le paquet globalement via `pipx` :

```bash
PIPX_HOME=/opt/pipx PIPX_BIN_DIR=/usr/local/bin pipx install whisper-ctranslate2
```

### Installer PeerTube Runner

Installez le paquet officiel `@peertube/peertube-runner` globalement avec `npm` :

```bash
npm install -g @peertube/peertube-runner
```

---

## 2. Créer l'utilisateur dédié et le service Systemd

Pour des raisons de sécurité, le runner doit tourner sous un compte système dédié sans privilèges `root`. Créez l'utilisateur `prunner` et son répertoire de travail `/srv/prunner` :

```bash
useradd -m -d /srv/prunner -s /bin/bash prunner
```

Créez ensuite le fichier de service `/etc/systemd/system/prunner.service`.

> **Note réseau (Dual-Stack IPv4/IPv6 SLAAC) :** Sur un conteneur LXC configuré en IPv6 automatique (SLAAC), le démon peut démarrer une fraction de seconde avant que l'adresse IPv6 globale ne soit validée (fin de l'état `tentative`) et que la route par défaut ne soit reçue. Sans attente, Node.js bascule immédiatement sur l'IPv4 publique. La directive `ExecStartPre` ci-dessous patiente jusqu'à 20 secondes que l'IPv6 soit pleinement routable avant de lancer le runner (et poursuit normalement si votre réseau n'utilise que l'IPv4).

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
ExecStartPre=/bin/sh -c 'i=0; while [ "$i" -lt 20 ]; do ip -6 addr show dev eth0 scope global | grep -v tentative | grep -q inet6 && ip -6 route show default | grep -q default && exit 0; sleep 1; i=$((i+1)); done; exit 0'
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

Rechargez systemd, activez le service au démarrage et lancez-le **avant** d'enregistrer le runner (le démon doit être actif pour créer son socket local) :

```bash
systemctl daemon-reload
systemctl enable --now prunner.service
systemctl status prunner.service --no-pager
```

---

## 3. Configurer PeerTube et enregistrer le runner

### Activer les runners distants dans l'interface web

Connectez-vous avec un compte administrateur sur votre instance PeerTube et activez la délégation des tâches dans **Administration → Paramètres → Configuration** :

1. **Général :** cochez **Permettre aux encodeurs distants de générer des storyboards** et **Activer les runners distants pour la transcription**, puis cliquez sur **Enregistrer**.
2. **VOD :** cochez **Activer les encodeurs distants pour le transcodage de la VOD** (ainsi que pour le Studio vidéo si utilisé), puis cliquez sur **Enregistrer**.
3. **Direct :** cochez **Activer les encodeurs distants pour le transcodage des flux en direct** si vous utilisez le streaming live.

### Générer un jeton d'inscription

1. Allez dans **Administration → Paramètres → Runners → Jetons d'inscription**.
2. Cliquez sur **Générer un jeton** et copiez la chaîne générée (au format `ptrrt-...`). Un même jeton reste valide sans limite de temps et peut être réutilisé pour plusieurs runners.

### Enregistrer le LXC auprès de l'instance

Sur le terminal de votre LXC, lancez la commande d'enregistrement avec l'utilisateur `prunner` en remplaçant :
- `https://peertube.exemple.tld` par l'URL de votre instance PeerTube ;
- `ptrrt-VOTRE-JETON-ICI` par le jeton copié à l'étape précédente ;
- `peertube-runner-lxc` par le nom de votre choix pour identifier ce runner.

```bash
sudo -u prunner peertube-runner register \
  --url [https://peertube.exemple.tld](https://peertube.exemple.tld) \
  --registration-token ptrrt-VOTRE-JETON-ICI \
  --runner-name "peertube-runner-lxc"
```

Le terminal affiche `PeerTube instance registered`. Votre LXC apparaît immédiatement en ligne dans **Administration → Paramètres → Runners → Encodeurs distants**.

---

## 4. Ajuster la configuration (`config.toml`)

Au premier démarrage, le service génère son fichier de configuration dans `/srv/prunner/.config/peertube-runner-nodejs/default/config.toml`. Adaptez le nombre de tâches parallèles (`concurrency`) et de threads CPU (`threads`) selon les ressources allouées à votre LXC (par exemple `concurrency = 2` et `threads = 2` pour un conteneur de 4 vCPU) :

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
url = "[https://peertube.exemple.tld](https://peertube.exemple.tld)"
runnerToken = "ptrt-..."
runnerName = "peertube-runner-lxc"
```

*(Note : lors de la toute première transcription, `whisper-ctranslate2` télécharge automatiquement le modèle `small` (~460 Mo) dans `/srv/prunner/.cache/`).*

Après toute modification du fichier `config.toml`, redémarrez le démon :

```bash
systemctl restart prunner.service
```

---

## 5. Réseau, Reverse Proxy et Pare-feu

### Vérifier le trajet 100 % LAN

Le runner télécharge les fichiers sources bruts et renvoie les vidéos encodées via l'URL HTTPS enregistrée. Vérifiez que le conteneur résout bien votre domaine vers l'IP locale de votre reverse proxy (via votre serveur DNS local) afin d'éviter que les gros transferts vidéo ne sortent sur Internet ou ne rebondissent sur votre routeur :

```bash
getent hosts peertube.exemple.tld
```

La commande doit retourner l'adresse IP locale de votre reverse proxy (par exemple `192.168.1.10`) et non votre IP publique.

### Règles du Reverse Proxy (Nginx Proxy Manager)

Sur l'hôte proxy de votre instance PeerTube, assurez-vous que l'option **Prise en charge de WebSockets** est activée et que la configuration avancée autorise les gros envois de fichiers sans interruption (timeout) :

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

- **Trafic entrant (`IN`) :** tout bloquer par défaut (`DROP`), en n'autorisant que le **port SSH (TCP 22)** depuis votre réseau local ou votre VPN (et éventuellement ICMP pour votre outil de supervision).
- **Trafic sortant (`OUT`) :** tout autoriser (`ACCEPT`) pour permettre les connexions HTTPS (`TCP 443`) vers votre reverse proxy et le téléchargement des mises à jour.

---

## 6. Automatiser les mises à jour (Script Bash)

Pour maintenir `@peertube/peertube-runner` et `whisper-ctranslate2` à jour sans interrompre un encodage en cours, créez le script idempotent `/root/scripts/update-runner.sh` :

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

Planifiez son exécution hebdomadaire dans la crontab (par exemple chaque samedi à 12h00) :

```bash
(crontab -l 2>/dev/null; echo "0 12 * * 6 /root/scripts/update-runner.sh >> /var/log/update-runner.log 2>&1") | crontab -
```

---

## 7. Déployer d'autres runners par clonage sur Proxmox

Il n'y a aucune limite au nombre de runners connectés à une instance PeerTube. Pour ajouter un second runner sur un autre nœud de votre infrastructure Proxmox, adaptez les variables suivantes dans les commandes ci-dessous :
- `<ID_SOURCE>` : l'identifiant du conteneur LXC runner existant (ex. `187`) ;
- `<NOUVEL_ID>` : l'identifiant du futur clone (ex. `189`) ;
- `<NOEUD_CIBLE>` : le nom du nœud Proxmox de destination (ex. `pve2`) ;
- `<NOUVELLE_IP>` et `<PASSERELLE>` : la nouvelle adresse IPv4 fixe en notation CIDR et la passerelle de votre réseau (ex. `192.168.1.51/24` et `192.168.1.1`).

1. **Cloner le conteneur depuis le nœud Proxmox source :**

```bash
pct stop <ID_SOURCE>
pct clone <ID_SOURCE> <NOUVEL_ID> --full --hostname peertube-runner-2 --target <NOEUD_CIBLE>
pct set <NOUVEL_ID> --net0 name=eth0,bridge=vmbr0,ip=<NOUVELLE_IP>,gw=<PASSERELLE>,ip6=auto,firewall=1
pct start <ID_SOURCE>
pct start <NOUVEL_ID>
```

*(Note : retirez `,ip6=auto` de la commande `pct set` si votre réseau local n'utilise pas IPv6).*

2. **Réinitialiser l'identité du clone et l'enregistrer sous un nouveau nom :**

Dans le terminal du nouveau LXC (`<NOUVEL_ID>`), supprimez l'ancienne configuration contenant le jeton d'authentification du premier runner, régénérez l'identifiant machine et enregistrez ce second nœud avec un nom distinct :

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
  --url [https://peertube.exemple.tld](https://peertube.exemple.tld) \
  --registration-token ptrrt-VOTRE-JETON-ICI \
  --runner-name "peertube-runner-lxc-2"
```

---

> **Auteur** : ce guide est proposé par **Amaury aka BlablaLinux**. Retrouvez tous mes services sur [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).
