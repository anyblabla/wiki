---
title: Gérer les matchers de notifications Proxmox VE et PBS en ligne de commande
description: >-
  Guide pratique pour auditer, corriger et ajouter des matchers de notifications
  (sync, backup, warnings, Gotify) sur Proxmox VE et Proxmox Backup Server en
  CLI.
published: true
date: '2027-01-02T13:11:10.692Z'
tags:
  - proxmox
  - proxmox ve
  - proxmox backup server
  - pbs
  - notification
  - gotify
  - cli
  - homelab
editor: markdown
dateCreated: '2026-12-30T16:10:16.072Z'
---

## À quoi servent les fichiers de configuration ?

Sur Proxmox, tout le système de notifications (cibles SMTP/Gotify/Webhook et règles de filtrage appelées *matchers*) est stocké dans un simple fichier texte. Les modifier en ligne de commande est souvent plus rapide pour faire un audit, corriger une erreur ou dupliquer une règle entre plusieurs serveurs.

| Système | Fichier des notifications | Fichiers des tâches associées | Commande de vérification |
| :--- | :--- | :--- | :--- |
| **Proxmox Backup Server (PBS)** | `/etc/proxmox-backup/notifications.cfg` | `sync.cfg`, `prune.cfg`, `verification.cfg` | `proxmox-backup-manager notification matcher list` |
| **Proxmox VE (PVE)** | `/etc/pve/notifications.cfg` *(partagé par tout le cluster)* | `/etc/pve/jobs.cfg` | `pvesh get /cluster/notifications/matchers --output-format text` |

> **Astuce** : faites toujours une copie de sauvegarde du fichier avant de le modifier (`.bak`). Sur un cluster Proxmox VE, `/etc/pve/` étant partagé, chaque modification est automatiquement répliquée sur tous les nœuds.

---

## Aperçu du résultat dans l'interface web

Cliquez sur une capture pour l'ouvrir en grand dans un nouvel onglet.

| Capture | Explication |
| :--- | :--- |
| <a href="/gerer-matchers-notifications-proxmox-ve-pbs-cli/pve-notifications-matchers.png" target="_blank" rel="noopener noreferrer"><img src="/gerer-matchers-notifications-proxmox-ve-pbs-cli/pve-notifications-matchers.png" alt="Notifications et matchers sur Proxmox VE" width="360"></a> | **Proxmox VE 9.3.1** : cibles actives (`notify-to-admin` via Gotify et `proxmenux-webhook`) et correspondances actives après correction (`backup-failures`, `backup-finished`, `cluster-failures`, `proxmenux-default`, `system-mail-to-gotify`, `system-updates-available`). `default-matcher` reste désactivé. |
| <a href="/gerer-matchers-notifications-proxmox-ve-pbs-cli/pbs-notifications-matchers.png" target="_blank" rel="noopener noreferrer"><img src="/gerer-matchers-notifications-proxmox-ve-pbs-cli/pbs-notifications-matchers.png" alt="Notifications et matchers sur Proxmox Backup Server" width="360"></a> | **Proxmox Backup Server 4.2.16** : cible Gotify (`notify-to-admin`) active et correspondances complètes pour `gc`, `package-updates`, `prune`, `verify` et les deux nouvelles règles `sync-job-failure` / `sync-job-success`. `default-matcher` reste désactivé. |

---

## 1. Auditer la configuration existante

### Sur Proxmox Backup Server (PBS)

Pour afficher en une seule fois les notifications, les tâches de synchronisation, de vérification et de *prune* :

```bash
echo "=== NOTIFICATIONS ===" && cat /etc/proxmox-backup/notifications.cfg && \
echo -e "\n=== SYNC JOBS ===" && cat /etc/proxmox-backup/sync.cfg 2>/dev/null && \
echo -e "\n=== VERIFY & PRUNE ===" && cat /etc/proxmox-backup/verification.cfg /etc/proxmox-backup/prune.cfg 2>/dev/null | grep -E "^(verify|prune):"
```

### Sur Proxmox VE (PVE)

Pour afficher le nom du cluster, le nombre de nœuds, les notifications et les tâches de sauvegarde planifiées :

```bash
echo "=== CLUSTER ===" && pvecm status 2>/dev/null | grep -E "Name:|Nodes:" && \
echo -e "\n=== NOTIFICATIONS ===" && cat /etc/pve/notifications.cfg 2>/dev/null && \
echo -e "\n=== JOBS ===" && cat /etc/pve/jobs.cfg 2>/dev/null
```

---

## 2. Proxmox Backup Server : exemples pratiques

### Ajouter les notifications pour les tâches de synchronisation (`sync`)

Par défaut, si aucun matcher ne cible le type `sync`, aucune alerte n'est envoyée lors d'une synchro locale ou distante. Voici comment ajouter deux matchers (succès et échec/warning) vers une cible Gotify (`notify-to-admin`).

Adaptez `pbs-01` (nom d'hôte) et `datastore1,datastore2` (vos datastores) :

```bash
cp /etc/proxmox-backup/notifications.cfg /etc/proxmox-backup/notifications.cfg.bak && \
cat << 'EOF' >> /etc/proxmox-backup/notifications.cfg

matcher: sync-job-failure
	comment Envoi toutes les alertes "sync-job-failure" via Gotify
	expression {"all-of":[{"match":{"type":"calendar","schedule":"mon..sun 0:00-23:59"}},{"match":{"type":"field","field":"type","values":["sync"]}},{"match":{"type":"field","field":"datastore","values":["datastore1","datastore2"]}},{"match":{"type":"field","field":"hostname","values":["pbs-01"]}},{"match":{"type":"severity","severities":["error","warning"]}}]}
	target notify-to-admin

matcher: sync-job-success
	comment Envoi toutes les alertes "sync-job-success" via Gotify
	expression {"all-of":[{"match":{"type":"calendar","schedule":"mon..sun 0:00-23:59"}},{"match":{"type":"field","field":"type","values":["sync"]}},{"match":{"type":"field","field":"datastore","values":["datastore1","datastore2"]}},{"match":{"type":"field","field":"hostname","values":["pbs-01"]}},{"match":{"type":"severity","severities":["info"]}}]}
	target notify-to-admin
EOF
proxmox-backup-manager notification matcher list
```

### Inclure les avertissements (`warning`) sur tous les matchers d'erreur

Si vos règles existantes ne filtrent que sur `error`, les tâches qui se terminent avec un avertissement passent inaperçues. Cette commande ajoute `warning` partout :

```bash
cp /etc/proxmox-backup/notifications.cfg /etc/proxmox-backup/notifications.cfg.bak && \
sed -i 's/"severities":\["error"\]/"severities":["error","warning"]/g' /etc/proxmox-backup/notifications.cfg && \
grep -n "severities" /etc/proxmox-backup/notifications.cfg
```

### Retirer les filtres `job-id` pour tout couvrir automatiquement

Lorsque vous filtrez par `job-id`, chaque nouvelle tâche de `prune`, `verify` ou `sync` créée plus tard doit être ajoutée manuellement dans le fichier. Pour éviter cet oubli et notifier automatiquement toutes les tâches présentes et futures :

```bash
cp /etc/proxmox-backup/notifications.cfg /etc/proxmox-backup/notifications.cfg.bak && \
sed -i 's/{"match":{"type":"field","field":"job-id","values":\[[^]]*\]}},//g' /etc/proxmox-backup/notifications.cfg && \
proxmox-backup-manager notification matcher list
```

---

## 3. Proxmox VE : exemples et pièges courants

### Piège fréquent : `match-field` en `mode all`

Dans `/etc/pve/notifications.cfg`, mettre deux lignes `match-field` différentes avec `mode all` crée une condition impossible :

```ini
# Mauvaise config (ne déclenche jamais, ou laisse tout passer avec invert-match true)
match-field exact:type=replication
match-field exact:type=fencing
mode all
```

Pour cibler l'un **ou** l'autre des deux types, il faut les regrouper sur la même ligne avec une virgule :

```ini
# Bonne config
matcher: cluster-failures
	comment Envoi toutes les alertes "cluster-failures" via Gotify
	match-field exact:type=replication,fencing
	match-severity error,warning
	mode all
	target notify-to-admin
```

### Recevoir les alertes système (`smartd`, ZFS, `cron`) dans Gotify

Par défaut, les courriels envoyés à `root` (alertes disques SMART, erreurs ZFS ou tâches cron) ne sont pas routés vers Gotify si aucun matcher ne cible `system-mail`.

Ajoutez ce matcher dans `/etc/pve/notifications.cfg` *(sans ligne `match-severity`, car ces alertes ont la gravité `unknown`)* :

```ini
matcher: system-mail-to-gotify
	comment Envoi des courriels système (smartd, ZFS, cron) vers Gotify
	match-field exact:type=system-mail
	mode all
	target notify-to-admin
```

> **Important (local à chaque nœud)** : contrairement à `/etc/pve/`, le fichier `/etc/aliases` et sa base `/etc/aliases.db` ne sont **pas** synchronisés par le cluster. Il faut vérifier et configurer la redirection sur **chaque nœud** :

```bash
# Vérifier si la redirection root et la base aliases.db existent
grep '^root:' /etc/aliases && ls -l /etc/aliases.db

# Si rien ne s'affiche, ajouter la redirection vers proxmox-mail-forward
echo 'root: "|/usr/libexec/proxmox-mail-forward"' >> /etc/aliases
newaliases
```

Si vous utilisez ZFS, vérifiez aussi que `zed` envoie bien ses alertes à `root` (sur chaque nœud concerné) :

```bash
if [ -f /etc/zfs/zed.d/zed.rc ]; then
  sed -i 's/^#\s*ZED_EMAIL_ADDR=.*/ZED_EMAIL_ADDR="root"/' /etc/zfs/zed.d/zed.rc
  grep -q '^ZED_EMAIL_ADDR=' /etc/zfs/zed.d/zed.rc || echo 'ZED_EMAIL_ADDR="root"' >> /etc/zfs/zed.d/zed.rc
  systemctl restart zfs-zed
fi
```

### Ajouter les `warning`, couvrir tous les nœuds et simplifier

- **Sauvegardes (`backup-failures`)** : utilisez `match-severity error,warning` au lieu de `error` seul.
- **Mises à jour (`system-updates-available`)** : si vous listez les nœuds avec `match-field exact:hostname=node1,node2`, tout nouveau nœud ajouté au cluster sera ignoré. Retirez simplement cette ligne `hostname` pour couvrir tout le cluster automatiquement.
- **Calendrier redondant** : la ligne `match-calendar mon..sun 0:00-23:59` est facultative (sans règle, Proxmox notifie déjà 24h/24 et 7j/7).

### Modifier un matcher proprement avec Python (exemple)

Pour modifier un bloc précis sans risquer de casser l'indentation par tabulations exigée par Proxmox :

```bash
cp /etc/pve/notifications.cfg /etc/pve/notifications.cfg.bak && \
python3 - << 'EOF'
path = "/etc/pve/notifications.cfg"
with open(path, "r") as f:
    content = f.read()

content = content.replace(
    "\tmatch-severity error\n",
    "\tmatch-severity error,warning\n"
)

with open(path, "w") as f:
    f.write(content)
print("OK - modifications appliquées.")
EOF
pvesh get /cluster/notifications/matchers --output-format text
```

---

## 4. Valider et nettoyer

1. **Vérifier sur PBS** :
   ```bash
   proxmox-backup-manager notification matcher list
   ```
2. **Vérifier sur PVE** *(note : l'option valide est `text`, pas `table`)* :
   ```bash
   pvesh get /cluster/notifications/matchers --output-format text
   ```
3. **Tester l'envoi `system-mail` vers Gotify** (à faire sur chaque nœud PVE où `/etc/aliases` a été modifié) :
   ```bash
   sendmail -t <<'EOF'
   To: root
   Subject: Test notification PVE (system-mail)

   Ceci est un test pour confirmer le routage system-mail -> Gotify.
   EOF
   journalctl -t proxmox-mail-forward -t postfix/local -n 10 --no-pager
   ```
   Si d'anciens mails étaient bloqués en attente (`deferred`) avant la création de `/etc/aliases.db`, vérifiez la file avec `postqueue -p` et videz-la au besoin avec `postsuper -d ALL deferred`.
4. **Restaurer en cas d'erreur de syntaxe** :
   - Sur PBS : `mv /etc/proxmox-backup/notifications.cfg.bak /etc/proxmox-backup/notifications.cfg`
   - Sur PVE : `mv /etc/pve/notifications.cfg.bak /etc/pve/notifications.cfg`
5. **Nettoyer les sauvegardes** une fois les premières notifications reçues :
   - Sur PBS : `rm /etc/proxmox-backup/notifications.cfg.bak*`
   - Sur PVE : `rm /etc/pve/notifications.cfg.bak*`

---

> **Auteur** : ce guide est proposé par **Amaury aka BlablaLinux**. Retrouvez tous mes services sur [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).
