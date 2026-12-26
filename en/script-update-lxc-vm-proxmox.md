---
title: Automating Proxmox VE VM and LXC Updates
description: >-
  This guide provides two Bash scripts to be executed via Cron on your Proxmox
  VE host to automate updates for Debian/Ubuntu-based virtual machines (VMs) and
  containers (LXC).
published: true
date: '2026-12-26T22:43:28.776Z'
tags:
  - lxc
  - proxmox
  - cron
  - crontab
  - script
  - vm
editor: markdown
dateCreated: '2026-12-13T13:15:05.810Z'
---

## 📦 Project Repositories

The scripts are available on the following two repositories:

- **GitHub:** https://github.com/anyblabla/proxmox-update-scripts
- **BlablaLinux Gitea:** https://gitea.blablalinux.be/blablalinux/proxmox-update-scripts

The **Gitea repository is synchronized with the GitHub repository**.

## ⚠️ Crucial Warnings Before Automation

### 1. Clusters with HA (High Availability) 🚫

**It is strongly discouraged to use these scripts on a Proxmox cluster with High Availability (HA) enabled.** Restart actions (`qm shutdown/start` or `pct reboot`) could be interpreted as failures by the HA system, leading to conflicts or unexpected migrations.

### 2. Reboot Is Not Guaranteed 🔄

The script detects the need for a reboot by checking the `/var/run/reboot-required` marker inside the guest. This check and the update require:

- The **QEMU Guest Agent** installed and functional (for VMs).
- A guest OS based on **Debian/Ubuntu**.

---

## 🔧 Part 1: Prerequisites: Installing `curl` and Gotify Notifications (Optional) 🔔

### 1. Installing `curl`

```bash
apt-get install curl -y
```

### 2. Gotify Notifications — Entirely Optional

Both scripts integrate [Gotify](https://gotify.net/) notifications at the end of execution (update performed, reboot, failure, or simple "OK") while systematically specifying the name of the concerned Proxmox node (`hostname`). In case of temporary unavailability of Gotify or the reverse proxy (for example during container restart during maintenance), `curl` automatically performs up to **6 retries spaced by 10 seconds**.

**This is not a technical dependency**: VM/LXC updates work independently of Gotify.

An `ENABLE_GOTIFY` switch is provided at the top of each script:

- **`ENABLE_GOTIFY=true`** (default): set `GOTIFY_URL` (e.g., `https://gotify.your-domain.tld`) and `GOTIFY_TOKEN` (your Gotify application token).
- **`ENABLE_GOTIFY=false`** : no notification is sent, no network call is attempted — no need to touch the other two variables.

---

## 🖥️ Part 2: Script for Virtual Machines (VMs)

This script uses the guest agent (`qm guest exec`) to safely check, update, and reboot VMs if necessary. It first simulates the update (dry-run): if no packages need updating, the VM is skipped without launching a real `apt-get`.

### Step 1: Creating the `update_vms.sh` Script

```bash
nano /usr/local/bin/update_vms.sh
```

⚠️ If you use Gotify, replace `https://gotify.your-domain.tld` and `YOUR_GOTIFY_TOKEN` with your own values. Otherwise, leave `ENABLE_GOTIFY=false`.

```bash
#!/bin/bash
#
# SCRIPT : update_vms.sh
# OBJECTIVE : Update all running Debian/Ubuntu VMs
# AUTHOR : Amaury aka BlablaLinux
# ==============================================================================

# --- GOTIFY PARAMETERS ---
ENABLE_GOTIFY=true # Set to "false" to completely disable Gotify notifications
GOTIFY_URL="[https://gotify.your-domain.tld](https://gotify.your-domain.tld)"
GOTIFY_TOKEN="YOUR_GOTIFY_TOKEN"

# --- SCRIPT PARAMETERS ---
LOGFILE="/var/log/update_vms_cron.log"
EXCLUDED_VMS="" # VM IDs to exclude (space-separated)
TARGET_VMID="$1" # Optional: ./update_vms.sh <VMID> to test on a single VM (cron = no argument = all VMs)
NODE_NAME=$(hostname)
SUCCESS_COUNT=0
FAILURE_COUNT=0
UPDATED_VMS_COUNT=0 # Counter for VMs that actually had updates
REBOOT_LIST=""

# Redirect output to log
exec 1>>$LOGFILE 2>&1

# --- GOTIFY NOTIFICATION FUNCTION (FORM-DATA METHOD WITH RETRY) ---
send_gotify_notification() {
    if [ "$ENABLE_GOTIFY" != "true" ]; then
        return 0
    fi
    local title="$1"
    local message="$2"
    local priority="$3"
    if curl -k -s --fail --retry 6 --retry-delay 10 --retry-all-errors \
        -X POST "$GOTIFY_URL/message?token=$GOTIFY_TOKEN" \
        -F "title=$title" \
        -F "message=$message" \
        -F "priority=$priority" > /dev/null 2>&1; then
        echo "Gotify notification sent successfully (priority $priority)."
    else
        echo "[ERROR] Failed to send Gotify notification after multiple attempts."
    fi
}

echo "=================================================="
echo "Starting VM updates on $(date)"
echo "=================================================="

# Internal commands for the VM
# Using a "VAL:" prefix to isolate the counter from the rest of the qm guest exec JSON
UPDATE_COMMAND_DRY_RUN="export DEBIAN_FRONTEND=noninteractive LC_ALL=C.UTF-8 && \
                        UPDATES=\$( (apt-get update -y --allow-releaseinfo-change 2>/dev/null && apt-get full-upgrade -s --assume-no 2>/dev/null) | grep -E '^(Inst|Upgr|Remv)' | wc -l ) && \
                        echo \"VAL:\$UPDATES\""

# Fix exit status for Apt (avoids snap's || true trap)
UPDATE_COMMAND_REAL="export DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a LC_ALL=C.UTF-8 && \
                     dpkg --configure -a && \
                     apt-get update -y --allow-releaseinfo-change && \
                     apt-get full-upgrade -y -o Dpkg::Options::=\"--force-confdef\" -o Dpkg::Options::=\"--force-confold\" && \
                     apt-get autoremove -y && \
                     apt-get clean && \
                     STATUS=\$? && \
                     (snap refresh 2>/dev/null || true) && \
                     exit \$STATUS"

REBOOT_CHECK_COMMAND="[ -f /var/run/reboot-required ] && echo 'REBOOT_YES' || echo 'REBOOT_NO'"

# Determine the list of VMs to process
# - Without argument (normal cron usage): all running VMs
# - With a VMID argument (manual test usage, e.g., ./update_vms.sh 168): only this VM
if [ -n "$TARGET_VMID" ]; then
    if ! /usr/sbin/qm status "$TARGET_VMID" 2>/dev/null | grep -q running; then
        echo "[ERROR] VM $TARGET_VMID not found or not running on this node. Aborting."
        exit 1
    fi
    VM_LIST="$TARGET_VMID"
    echo "--- TEST MODE: execution limited to VM $TARGET_VMID only ---"
else
    VM_LIST=$(/usr/sbin/qm list | grep running | awk '{print $1}')
fi

# Loop over targeted VMs
for VMID in $VM_LIST
do
    if [[ " $EXCLUDED_VMS " =~ " $VMID " ]]; then
        echo "    [SKIP] VM $VMID excluded."
        continue
    fi

    echo "--> Processing VMID $VMID..."

    # 1. Check for available updates (Simulation)
    echo "    - Simulating updates..."
    RAW_OUTPUT=$(/usr/sbin/qm guest exec $VMID --timeout 60 /bin/bash -- -c "$UPDATE_COMMAND_DRY_RUN" 2>/dev/null)

    # Targeted extraction of the number after "VAL:"
    APT_UPDATES_COUNT=$(echo "$RAW_OUTPUT" | grep -oP 'VAL:\K[0-9]+')

    # Ensure counter is a valid number
    if ! [[ "$APT_UPDATES_COUNT" =~ ^[0-9]+$ ]]; then
        APT_UPDATES_COUNT=0
    fi

    echo "    - $APT_UPDATES_COUNT APT packages to update."

    # Check if APT updates are needed
    if [ "$APT_UPDATES_COUNT" -gt 0 ]; then

        UPDATED_VMS_COUNT=$((UPDATED_VMS_COUNT + 1))
        echo "    - Executing real updates..."

        # 2. Executing real updates in two steps: ASYNCHRONOUS start
        # (--synchronous 0, returns PID immediately) then manual polling via
        # "qm guest exec-status". Why: classic synchronous calls
        # ("qm guest exec --timeout N ...") can return "Agent error: PID <n> does
        # not exist" even when the command has successfully started inside the guest
        # (known race condition on QEMU agent PID tracking during internal polling).
        # By separating start and polling, we can retry ONLY the status check
        # without ever relaunching apt-get a second time.
        START_OUT=$(/usr/sbin/qm guest exec $VMID --synchronous 0 /bin/bash -- -c "$UPDATE_COMMAND_REAL" 2>&1)
        EXEC_PID=$(echo "$START_OUT" | grep -oP '"pid"\s*:\s*\K[0-9]+')

        if [ -z "$EXEC_PID" ]; then
            echo "    [CRITICAL ERROR] Failed to start update command on VM $VMID."
            echo "    Raw qm guest exec output: $START_OUT"
            FAILURE_COUNT=$((FAILURE_COUNT + 1))
            continue
        fi

        echo "    - Command started (Guest PID: $EXEC_PID). Waiting for completion..."

        EXIT_CODE=""
        STATUS_OUT=""
        ELAPSED=0
        POLL_INTERVAL=5
        MAX_WAIT=1800

        while [ $ELAPSED -lt$MAX_WAIT ]; do
            STATUS_OUT=$(/usr/sbin/qm guest exec-status $VMID$EXEC_PID 2>&1)

            if echo "$STATUS_OUT" | grep -qi "does not exist"; then
                # Known transient error on QEMU agent side: retry TRACKING
                # (not a new launch) after a short pause.
                sleep 2
                ELAPSED=$((ELAPSED + 2))
                continue
            fi

            if echo "$STATUS_OUT" | grep -qP '"exited"\s*:\s*1'; then
                EXIT_CODE=$(echo "$STATUS_OUT" | grep -oP '"exitcode"\s*:\s*\K[0-9]+')
                break
            fi

            sleep $POLL_INTERVAL
            ELAPSED=$((ELAPSED + POLL_INTERVAL))
        done

        if [ -z "$EXIT_CODE" ]; then
            echo "    [CRITICAL ERROR] No usable result for VM $VMID after${ELAPSED}s (timeout or process killed by signal)."
            echo "    Last qm guest exec-status output: $STATUS_OUT"
            FAILURE_COUNT=$((FAILURE_COUNT + 1))
            continue
        elif [ "$EXIT_CODE" != "0" ]; then
            echo "    [CRITICAL ERROR] Update of VM $VMID failed (Exit Code:$EXIT_CODE). Continuing to next VM."
            FAILURE_COUNT=$((FAILURE_COUNT + 1))
            continue
        fi

        # 3. Check if reboot is needed
        echo "    - Checking if reboot is required..."
        REBOOT_CHECK_OUTPUT=$(/usr/sbin/qm guest exec $VMID --timeout 60 /bin/bash -- -c "$REBOOT_CHECK_COMMAND")

        if [[ "$REBOOT_CHECK_OUTPUT" == *"REBOOT_YES"* ]]; then
            echo "    [ALERT] Reboot required for VM $VMID. Restarting..."

            if [ -z "$REBOOT_LIST" ]; then
                REBOOT_LIST="$VMID"
            else
                REBOOT_LIST="$REBOOT_LIST,$VMID"
            fi

            # 4. Safe reboot
            echo "    - Shutting down VM $VMID..."
            /usr/sbin/qm shutdown $VMID --timeout 120

            if /usr/sbin/qm status $VMID | grep -q running; then
                echo "    - Graceful shutdown failed. Forcing stop..."
                /usr/sbin/qm stop $VMID
                sleep 5
            fi

            echo "    - Starting VM $VMID..."
            /usr/sbin/qm start $VMID
            echo "    [OK] Reboot of VM $VMID completed."
        else
            echo "    [OK] VM $VMID updated successfully. No critical reboot required."
        fi
        SUCCESS_COUNT=$((SUCCESS_COUNT + 1))
    else
        echo "    [SKIP] No APT updates detected. VM $VMID ignored."
    fi

done

echo "=================================================="
echo "End of VM updates on $(date)"
echo "=================================================="

# --- FINAL NOTIFICATION (ALWAYS SENT) ---
TOTAL_VMS_PROCESSED=$((SUCCESS_COUNT + FAILURE_COUNT))

if [ $FAILURE_COUNT -gt 0 ]; then
    TITLE="❌ VMs Update FAILURE(s) on $NODE_NAME"
    MESSAGE="$FAILURE_COUNT VMs out of $TOTAL_VMS_PROCESSED encountered an ERROR.$SUCCESS_COUNT VMs updated. Restarted: $REBOOT_LIST"
    PRIORITY=8
elif [ -n "$REBOOT_LIST" ]; then
    TITLE="⚠️ VMs Update Success & Reboot(s) on $NODE_NAME"
    MESSAGE="$UPDATED_VMS_COUNT VMs updated. Reboot performed on: $REBOOT_LIST"
    PRIORITY=6
elif [ $UPDATED_VMS_COUNT -gt 0 ]; then
    TITLE="✅ VMs Update SUCCESS on $NODE_NAME"
    MESSAGE="$UPDATED_VMS_COUNT VMs updated. No VM required a reboot."
    PRIORITY=4
else
    TITLE="✅ VMs Update — All Good on $NODE_NAME"
    MESSAGE="Script executed successfully. No updates required, no errors."
    PRIORITY=2
fi

send_gotify_notification "$TITLE" "$MESSAGE" $PRIORITY

exec 1>&- 2>&-
exit 0
```

### Step 2: Making the Script Executable

```bash
chmod +x /usr/local/bin/update_vms.sh
```

---

## 📦 Part 3: Script for Containers (LXC)

This script uses the `pct` tool to check, update, and directly restart containers if necessary. Same prior simulation logic as for VMs.

### Step 1: Creating the `update_lxcs.sh` Script

```bash
nano /usr/local/bin/update_lxcs.sh
```

⚠️ If you use Gotify, replace `https://gotify.your-domain.tld` and `YOUR_GOTIFY_TOKEN` with your own values. Otherwise, leave `ENABLE_GOTIFY=false`.

```bash
#!/bin/bash
#
# SCRIPT : update_lxcs.sh
# OBJECTIVE : Update all running Debian/Ubuntu LXC containers
# AUTHOR : Amaury aka BlablaLinux
# ==============================================================================

# --- GOTIFY PARAMETERS ---
ENABLE_GOTIFY=true # Set to "false" to completely disable Gotify notifications
GOTIFY_URL="[https://gotify.your-domain.tld](https://gotify.your-domain.tld)"
GOTIFY_TOKEN="YOUR_GOTIFY_TOKEN"

# --- SCRIPT PARAMETERS ---
LOGFILE="/var/log/update_lxcs_cron.log"
EXCLUDED_CTIDS="" # CTIDs to exclude (space-separated)
TARGET_CTID="$1" # Optional: ./update_lxcs.sh <CTID> to test on a single LXC (cron = no argument = all LXCs)
NODE_NAME=$(hostname)
SUCCESS_COUNT=0
FAILURE_COUNT=0
UPDATED_CT_COUNT=0 # Counter for CTs that actually had updates
REBOOT_LIST=""

exec 1>>$LOGFILE 2>&1

# --- GOTIFY NOTIFICATION FUNCTION (FORM-DATA METHOD WITH RETRY) ---
send_gotify_notification() {
    if [ "$ENABLE_GOTIFY" != "true" ]; then
        return 0
    fi
    local title="$1"
    local message="$2"
    local priority="$3"
    if curl -k -s --fail --retry 6 --retry-delay 10 --retry-all-errors \
        -X POST "$GOTIFY_URL/message?token=$GOTIFY_TOKEN" \
        -F "title=$title" \
        -F "message=$message" \
        -F "priority=$priority" > /dev/null 2>&1; then
        echo "Gotify notification sent successfully (priority $priority)."
    else
        echo "[ERROR] Failed to send Gotify notification after multiple attempts."
    fi
}

echo "=================================================="
echo "Starting LXC updates on $(date)"
echo "=================================================="

# Internal commands for the container
# APT update simulation: counts packages to install/upgrade/remove
# --allow-releaseinfo-change: prevents silent blocking during release changes
# (e.g., Debian trixie 13.5 → 13.6), where apt-get update returns a non-zero exit code
# without this flag, breaking the && and incorrectly returning 0 packages.
UPDATE_COMMAND_DRY_RUN="export DEBIAN_FRONTEND=noninteractive LC_ALL=C.UTF-8 && \
                        (apt-get update -y --allow-releaseinfo-change 2>/dev/null && apt-get full-upgrade -s --assume-no 2>/dev/null) | grep -E '^(Inst|Upgr|Remv)' | wc -l"

# Real update command
UPDATE_COMMAND_REAL="export DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a LC_ALL=C.UTF-8 && \
                     apt-get update -y --allow-releaseinfo-change && \
                     apt-get full-upgrade -y && \
                     apt-get autoremove -y && \
                     apt-get clean && \
                     STATUS=\$? && \
                     (snap refresh 2>/dev/null || true) && \
                     exit \$STATUS"

REBOOT_CHECK_COMMAND="[ -f /var/run/reboot-required ] && echo 'REBOOT_YES' || echo 'REBOOT_NO'"

# Determine the list of LXCs to process
# - Without argument (normal cron usage): all running LXCs
# - With a CTID argument (manual test usage, e.g., ./update_lxcs.sh 101): only this LXC
if [ -n "$TARGET_CTID" ]; then
    if ! /usr/sbin/pct status "$TARGET_CTID" 2>/dev/null | grep -q running; then
        echo "[ERROR] LXC $TARGET_CTID not found or not running on this node. Aborting."
        exit 1
    fi
    CT_LIST="$TARGET_CTID"
    echo "--- TEST MODE: execution limited to LXC $TARGET_CTID only ---"
else
    CT_LIST=$(/usr/sbin/pct list | grep running | awk '{print $1}')
fi

# Loop over targeted containers
for CTID in $CT_LIST
do
    if [[ " $EXCLUDED_CTIDS " =~ " $CTID " ]]; then
        echo "    [SKIP] Container $CTID excluded."
        continue
    fi

    echo "--> Processing container CTID $CTID..."

    # 1. Check for available updates (Simulation)
    echo "    - Simulating updates..."
    APT_UPDATES_COUNT=$(/usr/sbin/pct exec $CTID -- bash -c "$UPDATE_COMMAND_DRY_RUN" 2>/dev/null)
    APT_UPDATES_COUNT=${APT_UPDATES_COUNT//[^0-9]/} # Clean output to keep only the number

    if ! [[ "$APT_UPDATES_COUNT" =~ ^[0-9]+$ ]]; then
        APT_UPDATES_COUNT=0
    fi

    echo "    - $APT_UPDATES_COUNT APT packages to update."

    # 2. Execute updates only if necessary
    if [ "$APT_UPDATES_COUNT" -gt 0 ]; then

        UPDATED_CT_COUNT=$((UPDATED_CT_COUNT + 1))
        echo "    - Executing real updates..."

        # Execute real updates
        /usr/sbin/pct exec $CTID -- bash -c "$UPDATE_COMMAND_REAL"

        if [ $? -ne 0 ]; then
            echo "    [CRITICAL ERROR] Update of container $CTID failed. Continuing to next LXC."
            FAILURE_COUNT=$((FAILURE_COUNT + 1))
            continue
        fi

        # 3. Check if reboot is needed (Only if update was performed)
        echo "    - Checking if reboot is required..."
        REBOOT_CHECK_OUTPUT=$(/usr/sbin/pct exec $CTID -- bash -c "$REBOOT_CHECK_COMMAND")

        if [[ "$REBOOT_CHECK_OUTPUT" == *"REBOOT_YES"* ]]; then
            echo "    [ALERT] Reboot required for container $CTID. Restarting..."

            if [ -z "$REBOOT_LIST" ]; then
                REBOOT_LIST="$CTID"
            else
                REBOOT_LIST="$REBOOT_LIST,$CTID"
            fi

            # 4. Direct reboot (pct reboot)
            /usr/sbin/pct reboot $CTID --timeout 120

            echo "    [OK] Reboot of container $CTID completed."

        else
            echo "    [OK] Container $CTID updated successfully. No critical reboot required."
        fi
        SUCCESS_COUNT=$((SUCCESS_COUNT + 1))
    else
        echo "    [SKIP] No APT updates detected. Container $CTID ignored."
    fi
done

echo "=================================================="
echo "End of LXC updates on $(date)"
echo "=================================================="

# --- FINAL NOTIFICATION (ALWAYS SENT) ---
TOTAL_CT_PROCESSED=$((SUCCESS_COUNT + FAILURE_COUNT))

if [ $FAILURE_COUNT -gt 0 ]; then
    TITLE="❌ LXC Update FAILURE(s) on $NODE_NAME"
    MESSAGE="$FAILURE_COUNT LXCs encountered an ERROR.$SUCCESS_COUNT LXCs updated. Restarted: $REBOOT_LIST"
    PRIORITY=8
elif [ -n "$REBOOT_LIST" ]; then
    TITLE="⚠️ LXC Update Success & Reboot(s) on $NODE_NAME"
    MESSAGE="$UPDATED_CT_COUNT LXCs updated. Reboot performed on: $REBOOT_LIST"
    PRIORITY=6
elif [ $UPDATED_CT_COUNT -gt 0 ]; then
    TITLE="✅ LXC Update SUCCESS on $NODE_NAME"
    MESSAGE="$UPDATED_CT_COUNT LXCs updated. No LXC required a reboot."
    PRIORITY=4
else
    TITLE="✅ LXC Update — All Good on $NODE_NAME"
    MESSAGE="Script executed successfully. No updates required, no errors."
    PRIORITY=2
fi

send_gotify_notification "$TITLE" "$MESSAGE" $PRIORITY

exec 1>&- 2>&-
exit 0
```

### Step 2: Making the Script Executable

```bash
chmod +x /usr/local/bin/update_lxcs.sh
```

---

## 📅 Part 4: Scheduling with Cron

Use the **`root` user crontab** to ensure the necessary privileges.

1. Open the crontab:

```bash
crontab -e
```

2. Add the schedule lines. For example, to run them every **Sunday at 4:00 AM and 4:30 AM**:

```cron
# VM updates (every Sunday at 4:00 AM)
0 4 * * 0 /usr/local/bin/update_vms.sh

# LXC updates (every Sunday at 4:30 AM)
30 4 * * 0 /usr/local/bin/update_lxcs.sh
```

---

> **Author**: this guide is proposed by **Amaury aka BlablaLinux**. Find all my services on [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).
