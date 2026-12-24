# Rootkits
A tootkit is a collection of malicious computer software designed to enable access to a computer that is not otherwise allowed. After a successful intrusion into a system, usually the intruder will install a so aalled **Rootkit** to secure further access. Rootkit detection is dificult because a rootkit may be able to subvert the software that is intended to find it (rootkit scanner, antivirus)

## Overview & Architecture

**Rootkit Hunter (`rkhunter`)** is an open-source, POSIX-compliant security monitoring and auditing tool that scans Linux/Unix systems for known and unknown rootkits, backdoors, sniffers, and local exploits.

### How `rkhunter` Protects a Host
```
+-------------------------------------------------------------------+
|                        RHEL 10 / Linux Host                       |
|  1. Signature & Data Sync  --->  rkhunter --update                |
|     (Mirrors / Vulnerability DB)                                  |
|                                                                   |
|  2. Clean Baseline Snapshot ---> rkhunter --propupd               |
|     (SHA-256 hashes, permissions, inodes, timestamps -> rkhunter.dat)
|                                                                   |
|  3. Periodic Audit Scan     ---> rkhunter --check --sk            |
|     ├── Binary & File Property Verification                       |
|     ├── Rootkit Signature & String Matching                       |
|     ├── Hidden Files, Directories & Kernel Module Checks          |
|     └── Network Interface (Promiscuous Mode) & Startup Checks     |
|                                                                   |
|  4. Reporting & Alerting    ---> /var/log/rkhunter/rkhunter.log   |
+-------------------------------------------------------------------+
```

# Installation

### Option A: Red Hat Enterprise Linux 10 (Online via EPEL 10)

`rkhunter` is not included in the default RHEL BaseOS or AppStream repositories. You must first enable **CodeReady Builder (CRB)** and install **Extra Packages for Enterprise Linux (EPEL 10)**.


1. **Enable the CodeReady Builder (CRB) repository:**
   ```bash
   sudo subscription-manager repos --enable codeready-builder-for-rhel-10-$(arch)-rpms
   ```
2. **Install the EPEL 10 release package:**
   ```bash
   sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm -y
   ```

3. **Install Rootkit Hunter (`rkhunter`):**
   ```bash
   sudo dnf install rkhunter -y
   ```

---


## Initial Setup & Baseline Creation

**Important:** Perform these steps immediately after a clean OS installation—before exposing the server to untrusted networks—so your baseline reflects an uncompromised state.

1. **Update `rkhunter` signature and data files:**
   ```bash
   sudo rkhunter --update
   ```

2. **Build the clean file-properties baseline database (`/var/lib/rkhunter/db/rkhunter.dat`):**
   ```bash
   sudo rkhunter --propupd
   ```

3. **Run your first non-interactive baseline scan:**
   ```bash
   sudo rkhunter --check --sk
   ```
   * `--check` (`-c`): Executes a full system security scan.
   * `--sk` (`--skip-keypress`): Runs continuously without pausing after each test section.

---

## Running Security Scans

| Command | Description |
| :--- | :--- |
| `sudo rkhunter --check` | Runs an interactive full scan (prompts to press `[Enter]` between sections). |
| `sudo rkhunter --check --sk` | Runs a non-interactive full scan suitable for scripts and automation. |
| `sudo rkhunter --check --report-warnings-only` | Suppresses `[ OK ]` output and displays **only** warnings and suspicious findings. |
| `sudo rkhunter --versioncheck` | Checks if a newer version of `rkhunter` is available upstream. |
| `sudo rkhunter --list` | Lists all available tests, rootkit signatures, and supported Perl modules. |

### Log Files
All scan results, file property mismatches, and diagnostic details are recorded at:
* **RHEL 10:** `/var/log/rkhunter/rkhunter.log`
* **Debian / Ubuntu:** `/var/log/rkhunter.log`

---

## Configuration & Hardening (`/etc/rkhunter.conf`)

Avoid editing `/etc/rkhunter.conf` directly, as package upgrades may overwrite changes. Instead, place custom overrides in **`/etc/rkhunter.conf.local`**.


### Recommended `/etc/rkhunter.conf.local` Settings

```ini
# Update mirrors configuration (fixes invalid mirror errors on newer releases)
UPDATE_MIRRORS=1
MIRRORS_MODE=0
WEB_CMD=""

# Email alerting on warnings
MAIL-ON-WARNING="admin@gmail.com"
MAIL_CMD=mail -s "[rkhunter] Warning found on ${HOST_NAME}"

# Allow SSH root login check to match your /etc/ssh/sshd_config policy
# Set to 'yes' or 'prohibit-password' if permitted; 'no' if disabled
ALLOW_SSH_ROOT_USER=prohibit-password

# Allow modern SSH protocol 2
ALLOW_SSH_PROT_V1=0

# Whitelist legitimate hidden files/directories if flagged as false positives
# ALLOWHIDDENDIR=/etc/.java
# ALLOWHIDDENFILE=/etc/.updated
```

Validate configuration after making changes:
```bash
sudo rkhunter --config-check
```

---

## Automation (`cron` & `systemd`)

### Option 1: Daily `cron` Job
Create `/etc/cron.daily/rkhunter-check` and make it executable (`sudo chmod +x /etc/cron.daily/rkhunter-check`):

```bash
#!/bin/bash
/usr/bin/rkhunter --update --quiet
/usr/bin/rkhunter --cronjob --report-warnings-only
```

### Option 2: `systemd` Service & Timer (Recommended for RHEL 10)
1. **Create `/etc/systemd/system/rkhunter-audit.service`:**
   ```ini
   [Unit]
   Description=Rootkit Hunter Security Audit
   After=network-online.target

   [Service]
   Type=oneshot
   ExecStart=/usr/bin/rkhunter --update --quiet
   ExecStart=/usr/bin/rkhunter --check --sk --report-warnings-only
   ```

2. **Create `/etc/systemd/system/rkhunter-audit.timer`:**
   ```ini
   [Unit]
   Description=Daily Rootkit Hunter Security Audit Timer

   [Timer]
   OnCalendar=daily
   RandomizedDelaySec=1800
   Persistent=true

   [Install]
   WantedBy=timers.target
   ```

3. **Enable and start the timer:**
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now rkhunter-audit.timer
   ```

---

## Maintenance & Patch Workflow

Whenever you install or update system packages (`sudo dnf update` or `sudo apt upgrade`), core binaries (such as `/usr/bin/bash`, `/usr/bin/ssh`, or `/usr/bin/sudo`) will change legitimately, triggering file-property warnings on the next scan.

**Standard Post-Update Procedure:**
```bash
# 1. Apply system updates
sudo dnf update -y

# 2. Refresh the rkhunter file properties baseline
sudo rkhunter --propupd

# 3. Verify zero unexpected warnings remain
sudo rkhunter --check --report-warnings-only
```

---

## Troubleshooting Common Warnings

* **`Invalid WEB_CMD configuration option` during `--update`:**
  In `/etc/rkhunter.conf.local`, ensure `WEB_CMD=""` is set (replacing legacy `WEB_CMD="/bin/false"`), and verify `UPDATE_MIRRORS=1` and `MIRRORS_MODE=0`.
* **File Properties Warning After Package Updates:**
  Inspect `/var/log/rkhunter/rkhunter.log` to confirm the modified binary matches a recently updated RPM (`rpm -qf /path/to/binary` and `rpm -V <package>`). If verified legitimate, run `sudo rkhunter --propupd`.
* **SSH Root Access Warning (`Checking if SSH root access is allowed`):**
  Align `ALLOW_SSH_ROOT_USER` in `/etc/rkhunter.conf.local` with `PermitRootLogin` in `/etc/ssh/sshd_config`.



