---
title: >-
  Chiffrement de bout en bout et gestion des datastores sur Proxmox Backup
  Server
description: >-
  Guide pratique pour configurer le chiffrement de bout en bout sur Proxmox
  Backup Server, partager une clé unique entre clusters PVE et gérer proprement
  les datastores et namespaces en CLI ou GUI.
published: true
date: '2026-12-30T19:17:30.223Z'
tags:
  - proxmox
  - pbs
  - proxmox backup server
  - chiffrement
  - zfs
  - homelab
  - sauvegarde
editor: markdown
dateCreated: '2026-12-30T16:16:48.905Z'
---

Ce guide explique comment mettre en place un vrai chiffrement de bout en bout sur **Proxmox Backup Server (PBS)**, gérer une clé unique entre plusieurs clusters **Proxmox VE (PVE)** et administrer proprement ses datastores et namespaces sans risquer de casser un stockage existant.

> **Note :** remplace les valeurs entre chevrons (ex. `<nom-datastore>`, `<chemin-datastore>`, `<utilisateur@pbs>`) par celles de ton installation.

---

## 1. Principe du chiffrement de bout en bout

Pour que les sauvegardes soient réellement chiffrées de bout en bout :

* **La clé de chiffrement reste uniquement sur Proxmox VE (PVE)** : c'est le cluster qui chiffre les données avant l'envoi et qui les déchiffre lors de la restauration.
* **Les serveurs PBS ne possèdent aucune clé** : ils stockent et répliquent les blocs (*chunks*) chiffrés à l'aveugle, sans jamais pouvoir lire leur contenu.
* **Synchronisation en mode tirage (*pull*)** :
  * Dans l'onglet **Options**, laisser la case **Chiffré uniquement** cochée.
  * Dans l'onglet **Chiffrement**, laisser le champ **Clefs de déchiffrement** sur **Aucun** (si une clé y est ajoutée, PBS déchiffre les sauvegardes entrantes et les stocke en clair).

### Conséquences normales à connaître

* **Restauration fichier par fichier impossible depuis PBS** : l'icône de dossier est grisée dans l'onglet **Contenu** de PBS. Il faut passer par l'interface web de PVE (**Restauration de fichiers**) ou par `proxmox-backup-client` avec la clé fournie manuellement.
* **Suppression des clés dans PBS** : si une clé est déjà importée dans **Configuration > Clefs de chiffrement**, le bouton **Remove** reste grisé tant qu'elle est active. Il faut d'abord s'assurer qu'aucune tâche de synchro ne la référence, cliquer sur **Changer le statut d'archivage** pour l'archiver, puis cliquer sur **Remove**.

> **Attention :** avant de supprimer une clé sur un serveur PBS, toujours conserver une copie de secours du fichier `.enc` en dehors des serveurs Proxmox (par exemple dans un gestionnaire de mots de passe). Sans cette clé, il est impossible de restaurer les sauvegardes.

### Résultat attendu : une chaîne 3-2-1 chiffrée de bout en bout

### Résultat attendu : une chaîne 3-2-1 chiffrée de bout en bout

### Résultat attendu : une chaîne 3-2-1 chiffrée de bout en bout

| 1. Stockage principal | 2. Réplication locale | 3. Réplication distante |
| :---: | :---: | :---: |
| <a href="/pbs-chiffrement-bout-en-bout-gestion-datastores/pbs-chiffrement-01-datastore-principal.png" target="_blank" rel="noopener noreferrer"><img src="/pbs-chiffrement-bout-en-bout-gestion-datastores/pbs-chiffrement-01-datastore-principal.png" alt="Stockage principal"></a> | <a href="/pbs-chiffrement-bout-en-bout-gestion-datastores/pbs-chiffrement-02-datastore-principal.png" target="_blank" rel="noopener noreferrer"><img src="/pbs-chiffrement-bout-en-bout-gestion-datastores/pbs-chiffrement-02-datastore-principal.png" alt="Réplication locale"></a> | <a href="/pbs-chiffrement-bout-en-bout-gestion-datastores/pbs-chiffrement-03-datastore-principal.png" target="_blank" rel="noopener noreferrer"><img src="/pbs-chiffrement-bout-en-bout-gestion-datastores/pbs-chiffrement-03-datastore-principal.png" alt="Réplication distante"></a> |
| Chiffré et vérifié (`Tout va bien`) | Chiffré et vérifié (`Tout va bien`) | Chiffré (`Aucun` avant la 1ʳᵉ vérif) |

---

## 2. Utiliser une clé unique pour plusieurs clusters PVE

Si tu copies régulièrement des sauvegardes d'un namespace vers un autre (par exemple de `<namespace-a>` vers `<namespace-b>`) pour restaurer un invité sur un autre cluster PVE, utiliser **une seule clé maîtresse** évite les erreurs de déchiffrement.

1. Sur le premier cluster PVE, générer la clé de chiffrement sur le stockage PBS et la télécharger (fichier `.enc`).
2. Renommer librement le fichier pour le reconnaître facilement (Proxmox lit uniquement son contenu et son empreinte, pas son nom), en gardant l'extension `.enc` et sans espaces ni accents. Exemples :
   * `pve-pbs-<organisation>-master-2026.enc`
   * `pve-pbs-cle-principale-tous-clusters.enc`
3. Sur chaque autre stockage PBS déclaré dans les clusters PVE : aller dans **Centre de données > Stockage > <stockage-pbs> > Éditer > Chiffrement**, cocher **Modifier la clef de chiffrement existante**, choisir **Téléverser une clef de chiffrement client existante** et importer le fichier `.enc`.
4. Conserver les anciennes clés obsolètes dans un dossier d'archives séparé tant que toutes les anciennes sauvegardes ne sont pas purgées.

*Vérification :* la même empreinte de clé doit apparaître dans l'onglet **Chiffrement** de chaque stockage PBS côté PVE.

---

## 3. Sauvegarder la configuration d'un datastore avant intervention

Avant de supprimer ou recréer un datastore, toujours noter sa configuration exacte et ses tâches associées depuis le shell de PBS :

```bash
# Configuration des datastores (chemins, GC, notifications)
cat /etc/proxmox-backup/datastore.cfg

# Tâches automatiques liées (synchro, vérification, purge)
cat /etc/proxmox-backup/sync.cfg
cat /etc/proxmox-backup/verification.cfg
cat /etc/proxmox-backup/prune.cfg

# Permissions et tokens API
cat /etc/proxmox-backup/acl.cfg

# État des pools et datasets ZFS (si ton stockage utilise ZFS)
zfs list
zpool status
```

> **Point de vigilance :** vérifie toujours le `path` de ton datastore dans `datastore.cfg`. S'il pointe directement à la racine d'un pool ZFS (ex. `/rpool`) qui héberge aussi le système (`rpool/ROOT/...`) ou un autre stockage/cache (ex. `rpool/pbs-s3-cache`), **ne coche jamais l'option « Détruire les données »** et ne fais jamais de `rm -rf <chemin-du-pool>/*`.

---

## 4. Supprimer et recréer un datastore en CLI

Pour retirer un datastore de la configuration PBS **sans effacer ses données sur le disque** :

```bash
proxmox-backup-manager datastore remove <nom-datastore>
```

*Attention :* cette commande supprime également les tâches associées au datastore dans `sync.cfg`, `verification.cfg` et `prune.cfg`.

Pour le remettre immédiatement en réutilisant les blocs `.chunks` existants :

```bash
proxmox-backup-manager datastore create <nom-datastore> <chemin-datastore> \
  --reuse-datastore true \
  --gc-schedule "<planification-gc>" \
  --prune-schedule <planification-purge> \
  --notify-user <utilisateur@pbs> \
  --notification-mode notification-system
```

**Exemple concret à adapter :**

```bash
proxmox-backup-manager datastore create backup-zfs /mnt/datastore/backup-zfs \
  --reuse-datastore true \
  --gc-schedule "*-*-18,02 03:00" \
  --prune-schedule daily \
  --notify-user admin@pbs \
  --notification-mode notification-system
```

*(Si le dossier a été vidé au préalable, retirer simplement l'option `--reuse-datastore true`.)*

### Restaurer les tâches associées

La recréation d'un datastore ajoute une tâche de purge par défaut qu'on peut retirer avant de remettre ses propres règles :

```bash
# Lister et supprimer la tâche de purge par défaut
proxmox-backup-manager prune-job list
proxmox-backup-manager prune-job remove <id-de-la-tache-par-defaut>
```

On peut ensuite réinjecter ses blocs sauvegardés dans `/etc/proxmox-backup/sync.cfg`, `verification.cfg` et `prune.cfg`, puis vérifier avec :

```bash
proxmox-backup-manager sync-job list
proxmox-backup-manager verify-job list
proxmox-backup-manager prune-job list
```

---

## 5. Vider des namespaces et libérer l'espace disque

Pour repartir proprement sur des sauvegardes chiffrées **sans supprimer le datastore ni les tâches** :

1. Dans l'interface web de PBS, aller dans **Entrepôt de données > <nom-datastore> > Contenu** et vider le filtre **Espace de noms** pour afficher la racine.
2. Cliquer sur la **corbeille rouge** à côté de chaque namespace à vider et confirmer.
3. Cliquer sur **+ Ajouter un espace de noms** pour recréer immédiatement les namespaces vides avec exactement les mêmes noms.
   * *Les tâches de synchro, de purge et de vérification restent intactes et reprennent automatiquement leur fonctionnement.*
4. Aller dans **Tâches de purge et nettoyage**, puis dans la section du haut (**Tâches de purge des données** / *Garbage Collection*), cliquer sur **Lancer maintenant** — ou en ligne de commande :

```bash
proxmox-backup-manager garbage-collection start <nom-datastore>
```

*Rappel :* ne pas confondre **Tâches de purge des données** (en haut, le *Garbage Collection* qui libère l'espace disque) et **Tâches de purge** (en bas, le *Prune* qui gère la rétention des sauvegardes). Par sécurité, PBS applique un délai de **24 heures** avant de supprimer physiquement les blocs orphelins : l'espace disque sera libéré au passage suivant.

---

> **Auteur** : ce guide est proposé par **Amaury aka BlablaLinux**. Retrouvez tous mes services sur [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).
