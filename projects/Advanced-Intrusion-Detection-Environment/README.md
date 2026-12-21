# File Integrity Monitoring (FIM) with AIDE on RHEL

## Overview

This repository provides a complete, production-ready deployment guide and configuration reference for **AIDE (Advanced Intrusion Detection Environment)** on Red Hat Enterprise Linux (RHEL) and compatible derivatives. 

AIDE acts as a host-based intrusion detection system (HIDS) by taking a cryptographic snapshot of critical system files, directories, permissions, and SELinux contexts. Any unauthorized modifications, additions, or deletions are detected during scheduled or manual integrity audits.

---

## Architecture & Workflow

```text
+-------------------------------------------------------------------+
|                     1. Baseline Initialization                    |
|  /etc/aide.conf  --->  [ aide --init ]  --->  aide.db.new.gz      |
|                                                    |              |
|                                           (Rename to active DB)   |
|                                                    v              |
|                                            /var/lib/aide/aide.db.gz
+-------------------------------------------------------------------+
                                                     |
                                                     v
+-------------------------------------------------------------------+
|                   2. Scheduled / Manual Audit                     |
|  Live Filesystem  <--->  [ aide --check ]  <--->  aide.db.gz      |
|                                 |                                 |
|                    (Changes Detected / Clean)                     |
|                                 v                                 |
|                    /var/log/aide/aide.log                         |
+-------------------------------------------------------------------+
```
![aide --init](aide01.png)


## Prerequisites

* **Operating System:** RHEL 8 / 9 / 10 (or Rocky Linux / AlmaLinux)
* **Privileges:** `root` or `sudo` access
* **State:** Perform initial baseline generation on a **clean, trusted system** prior to exposing services to untrusted networks.

---

## Installation & Setup

### 1. Install the AIDE Package

```bash
sudo dnf install aide -y
aide -v
```

### 2. Configure Monitoring Rules (`/etc/aide.conf`)

AIDE evaluates rules defined in `/etc/aide.conf`. Rules combine attribute flags to specify what metadata and cryptographic hashes to track.

#### Common Attribute Flags

| Flag | Attribute Monitored |
| :--- | :--- |
| `p` | File permissions |
| `i` | Inode number |
| `n` | Number of hard links |
| `u` | User ownership (UID) |
| `g` | Group ownership (GID) |
| `s` | File size |
| `m` | Modification timestamp (`mtime`) |
| `c` | Change timestamp (`ctime`) |
| `acl` | POSIX Access Control Lists |
| `selinux` | SELinux security context |
| `xattrs` | Extended file attributes |
| `sha256` / `sha512` | Cryptographic file checksums |

#### Example Custom Rules

Add custom directory rules to `/etc/aide.conf` (prefix paths with `!` to exclude dynamic/noisy directories):

```ini
# Custom rule definition
WEBCONTENT = p+i+n+u+g+s+m+c+acl+selinux+xattrs+sha512

# Monitor web root while excluding cache and uploads
/var/www/html WEBCONTENT
!/var/www/html/wp-content/cache
!/var/www/html/wp-content/uploads
```

Validate configuration syntax before initializing:

```bash
sudo aide --config-check
```

### 3. Initialize the Baseline Database

Generate the initial snapshot and promote it to the active baseline database:

```bash
sudo aide --init
sudo mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz
```
![rename the aide.db.new.gz to aide.db.gz](aide02.png)

---

## Operational Usage

### Running a Manual Integrity Check

Compare the live filesystem against the baseline database:

```bash
sudo aide --check
```
![aide --check](aide03.png)


#### Understanding Exit Codes

| Exit Code | Meaning |
| :--- | :--- |
| `0` | No changes detected (clean check) |
| `1` | New files added |
| `2` | Files removed |
| `3` | New and removed files detected |
| `4` | Files changed |
| `5` | New and changed files detected |
| `6` | Removed and changed files detected |
| `7` | New, removed, and changed files detected |

### Updating the Baseline After Legitimate Changes

Whenever you apply OS patches (`dnf update`) or intentionally modify configuration files, update the database to prevent false positives:

```bash
sudo aide --update
sudo mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz
```

---

## Automating Daily Audits

Configure a `systemd` service and timer (or cron job) to run daily checks automatically.

### Option A: Using Cron (`/etc/cron.d/aide`)

```bash
echo "0 3 * * * root /usr/sbin/aide --check > /var/log/aide/aide-daily.log 2>&1" | sudo tee /etc/cron.d/aide
sudo chmod 644 /etc/cron.d/aide
```

### Option B: Using a Systemd Timer

1. Create `/etc/systemd/system/aide-check.service`:

```ini
[Unit]
Description=AIDE File Integrity Check
After=local-fs.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/aide --check
```

![aide systemd service](aide04.png)


2. Create `/etc/systemd/system/aide-check.timer`:

```ini
[Unit]
Description=Daily AIDE File Integrity Check

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```
![aide daily report automation timer](aide05.png)


3. Enable and start the timer:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now aide-check.timer
```

---
![enable aide-check.timer](aide06.png)


## Security Hardening Best Practices

1. **Off-Host / Read-Only Storage:** An attacker with root privileges can modify `/var/lib/aide/aide.db.gz` and `/etc/aide.conf` to mask intrusions. Store golden copies on read-only media, an immutable object bucket, or a remote management server.
2. **Verify Binary Integrity:** Periodically verify the AIDE binary itself using RPM verification (`rpm -V aide`) before running audits.
3. **Centralized Logging:** Forward `/var/log/aide/` alerts to a central SIEM or syslog server so local log deletion does not hide tampering.

---
