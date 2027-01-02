---
title: End-to-End Encryption and Datastore Management on Proxmox Backup Server
description: >-
  Practical guide to configuring end-to-end encryption on Proxmox Backup Server,
  sharing a single key across PVE clusters, and properly managing datastores and
  namespaces via CLI or GUI.
published: true
date: '2027-01-02T13:23:33.205Z'
tags:
  - proxmox
  - pbs
  - proxmox backup server
  - encryption
  - zfs
  - homelab
  - backup
editor: markdown
dateCreated: '2027-01-02T13:23:33.205Z'
---

This guide explains how to set up true end-to-end encryption on **Proxmox Backup Server (PBS)**, manage a single key across multiple **Proxmox VE (PVE)** clusters, and properly administer datastores and namespaces without risking breaking an existing storage setup.

> **Note:** replace values inside angle brackets (e.g., `<datastore-name>`, `<datastore-path>`, `<user@pbs>`) with those of your installation.

---

## 1. End-to-End Encryption Principle

For backups to be truly end-to-end encrypted:

* **The encryption key remains exclusively on Proxmox VE (PVE)**: the cluster encrypts data before sending it and decrypts it during restoration.
* **PBS servers possess no keys**: they store and replicate encrypted chunks blindly, without ever being able to read their contents.
* **Pull-mode synchronization**:
  * In the **Options** tab, leave the **Encrypted only** checkbox checked.
  * In the **Encryption** tab, leave the **Encryption Keys** field set to **None** (if a key is added here, PBS decrypts incoming backups and stores them in plain text).

### Normal consequences to know

* **File-by-file restoration impossible directly from PBS**: the folder icon is greyed out in the **Content** tab of PBS. You must use the PVE web interface (**File Restoration**) or `proxmox-backup-client` with the key provided manually.
* **Removing keys in PBS**: if a key is already imported under **Configuration > Encryption Keys**, the **Remove** button remains greyed out as long as it is active. You must first ensure no sync task references it, click on **Change Archive Status** to archive it, and then click **Remove**.

> **Warning:** before deleting a key on a PBS server, always keep a backup copy of the `.enc` file outside the Proxmox servers (for example, in a password manager). Without this key, it is impossible to restore backups.

### Expected result: an end-to-end encrypted 3-2-1 chain

| 1. Primary storage | 2. Local replication | 3. Remote replication |
| :---: | :---: | :---: |
| <a href="/pbs-chiffrement-bout-en-bout-gestion-datastores/pbs-chiffrement-01-datastore-principal.png" target="_blank" rel="noopener noreferrer"><img src="/pbs-chiffrement-bout-en-bout-gestion-datastores/pbs-chiffrement-01-datastore-principal.png" alt="Primary storage"></a> | <a href="/pbs-chiffrement-bout-en-bout-gestion-datastores/pbs-chiffrement-02-datastore-principal.png" target="_blank" rel="noopener noreferrer"><img src="/pbs-chiffrement-bout-en-bout-gestion-datastores/pbs-chiffrement-02-datastore-principal.png" alt="Local replication"></a> | <a href="/pbs-chiffrement-bout-en-bout-gestion-datastores/pbs-chiffrement-03-datastore-principal.png" target="_blank" rel="noopener noreferrer"><img src="/pbs-chiffrement-bout-en-bout-gestion-datastores/pbs-chiffrement-03-datastore-principal.png" alt="Remote replication"></a> |
| Encrypted and verified (`Everything is good`) | Encrypted and verified (`Everything is good`) | Encrypted (`None` before 1st verification) |

---

## 2. Using a Single Key for Multiple PVE Clusters

If you regularly copy backups from one namespace to another (e.g., from `<namespace-a>` to `<namespace-b>`) to restore a guest on another PVE cluster, using **a single master key** avoids decryption errors.

1. On the first PVE cluster, generate the encryption key on the PBS storage and download it (`.enc` file).
2. Freely rename the file to recognize it easily (Proxmox only reads its content and fingerprint, not its name), keeping the `.enc` extension and without spaces or accents. Examples:
   * `pve-pbs-<organization>-master-2026.enc`
   * `pve-pbs-main-key-all-clusters.enc`
3. On each other PBS storage declared in the PVE clusters: go to **Datacenter > Storage > <pbs-storage> > Edit > Encryption**, check **Modify existing encryption key**, choose **Upload existing client encryption key**, and import the `.enc` file.
4. Keep old obsolete keys in a separate archive folder until all old backups are purged.

*Verification:* the same key fingerprint must appear in the **Encryption** tab of each PBS storage on the PVE side.

---

## 3. Backing Up a Datastore Configuration Before Intervention

Before deleting or recreating a datastore, always note its exact configuration and associated tasks from the PBS shell:

```bash
# Datastore configuration (paths, GC, notifications)
cat /etc/proxmox-backup/datastore.cfg

# Associated automated tasks (sync, verification, prune)
cat /etc/proxmox-backup/sync.cfg
cat /etc/proxmox-backup/verification.cfg
cat /etc/proxmox-backup/prune.cfg

# Permissions and API tokens
cat /etc/proxmox-backup/acl.cfg

# ZFS pool and dataset status (if your storage uses ZFS)
zfs list
zpool status
```

> **Watchpoint:** always verify the `path` of your datastore in `datastore.cfg`. If it points directly to the root of a ZFS pool (e.g., `/rpool`) that also hosts the system (`rpool/ROOT/...`) or another storage/cache (e.g., `rpool/pbs-s3-cache`), **never check the "Destroy data" option** and never run `rm -rf <pool-path>/*`.

---

## 4. Deleting and Recreating a Datastore via CLI

To remove a datastore from the PBS configuration **without erasing its data on disk**:

```bash
proxmox-backup-manager datastore remove <datastore-name>
```

*Note:* this command also deletes associated tasks for the datastore in `sync.cfg`, `verification.cfg`, and `prune.cfg`.

To add it back immediately reusing existing `.chunks` blocks:

```bash
proxmox-backup-manager datastore create <datastore-name> <datastore-path> \
  --reuse-datastore true \
  --gc-schedule "<gc-schedule>" \
  --prune-schedule <prune-schedule> \
  --notify-user <user@pbs> \
  --notification-mode notification-system
```

**Concrete example to adapt:**

```bash
proxmox-backup-manager datastore create backup-zfs /mnt/datastore/backup-zfs \
  --reuse-datastore true \
  --gc-schedule "*-*-18,02 03:00" \
  --prune-schedule daily \
  --notify-user admin@pbs \
  --notification-mode notification-system
```

*(If the folder was emptied beforehand, simply remove the `--reuse-datastore true` option.)*

### Restoring Associated Tasks

Recreating a datastore adds a default prune task which can be removed before putting back your own rules:

```bash
# List and delete the default prune task
proxmox-backup-manager prune-job list
proxmox-backup-manager prune-job remove <id-of-default-task>
```

You can then re-inject your saved blocks into `/etc/proxmox-backup/sync.cfg`, `verification.cfg`, and `prune.cfg`, then verify with:

```bash
proxmox-backup-manager sync-job list
proxmox-backup-manager verify-job list
proxmox-backup-manager prune-job list
```

---

## 5. Emptying Namespaces and Freeing Disk Space

To start fresh on encrypted backups **without deleting the datastore or tasks**:

1. In the PBS web interface, go to **Datastore > <datastore-name> > Content** and clear the **Namespace** filter to display the root.
2. Click on the **red trash can** next to each namespace to empty and confirm.
3. Click on **+ Add Namespace** to immediately recreate empty namespaces with exactly the same names.
   * *Sync, prune, and verification tasks remain intact and automatically resume operation.*
4. Go to **Garbage Collection**, then in the top section (**Garbage Collection**), click **Start Now** — or via command line:

```bash
proxmox-backup-manager garbage-collection start <datastore-name>
```

*Reminder:* do not confuse **Garbage Collection** (at the top, which frees disk space) and **Prune Jobs** (at the bottom, which manage backup retention). For safety, PBS applies a **24-hour** delay before physically deleting orphan blocks: disk space will be freed on the next run.

---

> **Author**: this guide is proposed by **Amaury aka BlablaLinux**. Find all my services on [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).

