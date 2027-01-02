---
title: Managing Proxmox VE and PBS Notification Matchers via Command Line
description: >-
  Practical guide to auditing, correcting, and adding notification matchers
  (sync, backup, warnings, Gotify) on Proxmox VE and Proxmox Backup Server via
  CLI.
published: true
date: '2027-01-02T13:17:47.570Z'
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
dateCreated: '2027-01-02T13:17:47.570Z'
---

## What are configuration files used for?

On Proxmox, the entire notification system (SMTP/Gotify/Webhook targets and filtering rules called *matchers*) is stored in a simple text file. Modifying them via the command line is often faster for performing an audit, correcting an error, or duplicating a rule across multiple servers.

| System | Notification file | Associated task files | Verification command |
| :--- | :--- | :--- | :--- |
| **Proxmox Backup Server (PBS)** | `/etc/proxmox-backup/notifications.cfg` | `sync.cfg`, `prune.cfg`, `verification.cfg` | `proxmox-backup-manager notification matcher list` |
| **Proxmox VE (PVE)** | `/etc/pve/notifications.cfg` *(shared across the cluster)* | `/etc/pve/jobs.cfg` | `pvesh get /cluster/notifications/matchers --output-format text` |

> **Tip**: Always make a backup copy of the file before modifying it (`.bak`). On a Proxmox VE cluster, since `/etc/pve/` is shared, every modification is automatically replicated to all nodes.

---

## Overview of the result in the web interface

Click on a thumbnail to open it larger in a new tab.

| Screenshot | Explanation |
| :--- | :--- |
| <a href="/gerer-matchers-notifications-proxmox-ve-pbs-cli/pve-notifications-matchers.png" target="_blank" rel="noopener noreferrer"><img src="/gerer-matchers-notifications-proxmox-ve-pbs-cli/pve-notifications-matchers.png" alt="Notifications and matchers on Proxmox VE" width="360"></a> | **Proxmox VE 9.3.1**: active targets (`notify-to-admin` via Gotify and `proxmenux-webhook`) and active matchers after correction (`backup-failures`, `backup-finished`, `cluster-failures`, `proxmenux-default`, `system-mail-to-gotify`, `system-updates-available`). `default-matcher` remains disabled. |
| <a href="/gerer-matchers-notifications-proxmox-ve-pbs-cli/pbs-notifications-matchers.png" target="_blank" rel="noopener noreferrer"><img src="/gerer-matchers-notifications-proxmox-ve-pbs-cli/pbs-notifications-matchers.png" alt="Notifications and matchers on Proxmox Backup Server" width="360"></a> | **Proxmox Backup Server 4.2.16**: active Gotify target (`notify-to-admin`) and complete matchers for `gc`, `package-updates`, `prune`, `verify`, and the two new rules `sync-job-failure` / `sync-job-success`. `default-matcher` remains disabled. |

---

## 1. Auditing existing configuration

### On Proxmox Backup Server (PBS)

To display notifications, sync jobs, verification jobs, and prune jobs all at once:

```bash
echo "=== NOTIFICATIONS ===" && cat /etc/proxmox-backup/notifications.cfg && \
echo -e "\n=== SYNC JOBS ===" && cat /etc/proxmox-backup/sync.cfg 2>/dev/null && \
echo -e "\n=== VERIFY & PRUNE ===" && cat /etc/proxmox-backup/verification.cfg /etc/proxmox-backup/prune.cfg 2>/dev/null | grep -E "^(verify|prune):"
```

### On Proxmox VE (PVE)

To display cluster name, node count, notifications, and scheduled backup jobs:

```bash
echo "=== CLUSTER ===" && pvecm status 2>/dev/null | grep -E "Name:|Nodes:" && \
echo -e "\n=== NOTIFICATIONS ===" && cat /etc/pve/notifications.cfg 2>/dev/null && \
echo -e "\n=== JOBS ===" && cat /etc/pve/jobs.cfg 2>/dev/null
```

---

## 2. Proxmox Backup Server: practical examples

### Adding notifications for synchronization tasks (`sync`)

By default, if no matcher targets the `sync` type, no alert is sent during a local or remote sync. Here is how to add two matchers (success and failure/warning) targeting a Gotify endpoint (`notify-to-admin`).

Adapt `pbs-01` (hostname) and `datastore1,datastore2` (your datastores):

```bash
cp /etc/proxmox-backup/notifications.cfg /etc/proxmox-backup/notifications.cfg.bak && \
cat << 'EOF' >> /etc/proxmox-backup/notifications.cfg

matcher: sync-job-failure
	comment Send all "sync-job-failure" alerts via Gotify
	expression {"all-of":[{"match":{"type":"calendar","schedule":"mon..sun 0:00-23:59"}},{"match":{"type":"field","field":"type","values":["sync"]}},{"match":{"type":"field","field":"datastore","values":["datastore1","datastore2"]}},{"match":{"type":"field","field":"hostname","values":["pbs-01"]}},{"match":{"type":"severity","severities":["error","warning"]}}]}
	target notify-to-admin

matcher: sync-job-success
	comment Send all "sync-job-success" alerts via Gotify
	expression {"all-of":[{"match":{"type":"calendar","schedule":"mon..sun 0:00-23:59"}},{"match":{"type":"field","field":"type","values":["sync"]}},{"match":{"type":"field","field":"datastore","values":["datastore1","datastore2"]}},{"match":{"type":"field","field":"hostname","values":["pbs-01"]}},{"match":{"type":"severity","severities":["info"]}}]}
	target notify-to-admin
EOF
proxmox-backup-manager notification matcher list
```

### Including warnings (`warning`) on all error matchers

If your existing rules only filter on `error`, tasks ending with a warning go unnoticed. This command adds `warning` everywhere:

```bash
cp /etc/proxmox-backup/notifications.cfg /etc/proxmox-backup/notifications.cfg.bak && \
sed -i 's/"severities":\["error"\]/"severities":["error","warning"]/g' /etc/proxmox-backup/notifications.cfg && \
grep -n "severities" /etc/proxmox-backup/notifications.cfg
```

### Removing `job-id` filters to cover everything automatically

When filtering by `job-id`, every new `prune`, `verify`, or `sync` task created later must be added manually to the file. To avoid missing any and automatically notify all present and future tasks:

```bash
cp /etc/proxmox-backup/notifications.cfg /etc/proxmox-backup/notifications.cfg.bak && \
sed -i 's/{"match":{"type":"field","field":"job-id","values":\[[^]]*\]}},//g' /etc/proxmox-backup/notifications.cfg && \
proxmox-backup-manager notification matcher list
```

---

## 3. Proxmox VE: examples and common pitfalls

### Frequent pitfall: `match-field` in `mode all`

In `/etc/pve/notifications.cfg`, setting two different `match-field` lines with `mode all` creates an impossible condition:

```ini
# Bad config (never triggers, or lets everything pass if invert-match true)
match-field exact:type=replication
match-field exact:type=fencing
mode all
```

To target one **or** the other of the two types, they must be grouped on the same line separated by a comma:

```ini
# Good config
matcher: cluster-failures
	comment Send all "cluster-failures" alerts via Gotify
	match-field exact:type=replication,fencing
	match-severity error,warning
	mode all
	target notify-to-admin
```

### Receiving system alerts (`smartd`, ZFS, `cron`) in Gotify

By default, emails sent to `root` (SMART disk alerts, ZFS errors, or cron jobs) are not routed to Gotify if no matcher targets `system-mail`.

Add this matcher to `/etc/pve/notifications.cfg` *(without a `match-severity` line, as these alerts have `unknown` severity)*:

```ini
matcher: system-mail-to-gotify
	comment Send system emails (smartd, ZFS, cron) to Gotify
	match-field exact:type=system-mail
	mode all
	target notify-to-admin
```

> **Important (local to each node)**: unlike `/etc/pve/`, the `/etc/aliases` file and its database `/etc/aliases.db` are **not** synchronized by the cluster. You must check and configure the redirection on **each node**:

```bash
# Check if root redirection and aliases.db database exist
grep '^root:' /etc/aliases && ls -l /etc/aliases.db

# If nothing is displayed, add the redirection to proxmox-mail-forward
echo 'root: "|/usr/libexec/proxmox-mail-forward"' >> /etc/aliases
newaliases
```

If you use ZFS, also verify that `zed` correctly sends its alerts to `root` (on each concerned node):

```bash
if [ -f /etc/zfs/zed.d/zed.rc ]; then
  sed -i 's/^#\s*ZED_EMAIL_ADDR=.*/ZED_EMAIL_ADDR="root"/' /etc/zfs/zed.d/zed.rc
  grep -q '^ZED_EMAIL_ADDR=' /etc/zfs/zed.d/zed.rc || echo 'ZED_EMAIL_ADDR="root"' >> /etc/zfs/zed.d/zed.rc
  systemctl restart zfs-zed
fi
```

### Adding `warning`, covering all nodes, and simplifying

- **Backups (`backup-failures`)**: use `match-severity error,warning` instead of `error` alone.
- **Updates (`system-updates-available`)**: if you list nodes with `match-field exact:hostname=node1,node2`, any new node added to the cluster will be ignored. Simply remove this `hostname` line to cover the entire cluster automatically.
- **Redundant calendar**: the line `match-calendar mon..sun 0:00-23:59` is optional (without a rule, Proxmox already notifies 24/7).

### Modifying a matcher cleanly with Python (example)

To modify a specific block without risking breaking the tab indentation required by Proxmox:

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
print("OK - modifications applied.")
EOF
pvesh get /cluster/notifications/matchers --output-format text
```

---

## 4. Validate and cleanup

1. **Verify on PBS**:
   ```bash
   proxmox-backup-manager notification matcher list
   ```
2. **Verify on PVE** *(note: the valid option is `text`, not `table`)*:
   ```bash
   pvesh get /cluster/notifications/matchers --output-format text
   ```
3. **Test `system-mail` delivery to Gotify** (to be done on each PVE node where `/etc/aliases` was modified):
   ```bash
   sendmail -t <<'EOF'
   To: root
   Subject: Test PVE notification (system-mail)

   This is a test to confirm system-mail -> Gotify routing.
   EOF
   journalctl -t proxmox-mail-forward -t postfix/local -n 10 --no-pager
   ```
   If old emails were stuck in queue (`deferred`) before creating `/etc/aliases.db`, check the queue with `postqueue -p` and flush it if needed with `postsuper -d ALL deferred`.
4. **Restore in case of syntax error**:
   - On PBS: `mv /etc/proxmox-backup/notifications.cfg.bak /etc/proxmox-backup/notifications.cfg`
   - On PVE: `mv /etc/pve/notifications.cfg.bak /etc/pve/notifications.cfg`
5. **Cleanup backups** once the first notifications are received:
   - On PBS: `rm /etc/proxmox-backup/notifications.cfg.bak*`
   - On PVE: `rm /etc/pve/notifications.cfg.bak*`

---

> **Author**: this guide is proposed by **Amaury aka BlablaLinux**. Find all my services on [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).

