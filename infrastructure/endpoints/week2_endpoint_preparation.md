# Week 2 — Task 1: Enterprise Endpoint Preparation

**Author:** Nithin
**Date:** August 23, 2026
**Objective:** Prepare SOC-Windows10 and SOC-Ubuntu-Web as stable, updated, network-ready, log-producing endpoints for future Wazuh monitoring.

---

## 1. Endpoint Information

### SOC-Windows10

| Field | Value |
|---|---|
| Hostname | `[redacted workstation hostname]` |
| IPv4 Address | `192.168.10.10` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | Not configured (blank) |
| MAC Address | `[redacted MAC]` |
| Network Mode | VirtualBox Internal Network (`intnet`) |

### SOC-Ubuntu-Web

| Field | Value |
|---|---|
| Hostname | `soc-ubuntu-web` |
| OS | Ubuntu 24.04.4 LTS |
| Kernel | 6.8.0-136-generic (x86_64) |
| IPv4 Address | `192.168.10.20/24` |
| Interface | `enp0s3` |
| MAC Address | `[redacted MAC]` |
| Route | `192.168.10.0/24 dev enp0s3` (local subnet only, no default route) |
| Network Config | Static IP set via `/etc/netplan/50-cloud-init.yaml` (`dhcp4: no`) |
| Network Mode | VirtualBox Internal Network (`intnet`) |

---

## 2. Connectivity Test Results

Both endpoints are attached to a VirtualBox **Internal Network** (`intnet`), which is isolated by design and has no route to the internet. This is expected for the current lab setup, not a fault.

| Endpoint | Command | Result |
|---|---|---|
| SOC-Windows10 | `ping 8.8.8.8` | Failed — General failure, 100% packet loss (4/4) |
| SOC-Ubuntu-Web | `ping -c 4 8.8.8.8` | Failed — "Network is unreachable" (no default gateway) |

**Note:** `apt update`/`upgrade` on Ubuntu also returned DNS resolution errors (`Temporary failure resolving 'archive.ubuntu.com'`, `security.ubuntu.com`) for the same reason — no route out of the internal network. All previously cached packages were already up to date, so this did not block tool installation.

---

## 3. System Update & Tool Installation (SOC-Ubuntu-Web)

Commands run:
```
sudo apt update
sudo apt upgrade -y
sudo apt install curl wget git net-tools openssh-server -y
```

Result: All packages (`curl`, `wget`, `git`, `net-tools`, `openssh-server`) were already installed at their latest available versions. No changes required.

---

## 4. Log Verification

### Ubuntu

Commands run:
```
sudo tail -n 50 /var/log/auth.log
sudo journalctl -n 50
```
Both commands returned active, populated logs confirming the system is generating auth and systemd journal events as expected (sudo sessions, cron jobs, service starts/stops, etc.).

### Windows

- **Event Viewer → Windows Logs → Security**: Confirmed active logging. Verified filtered view on Event ID `4624, 4634` (logon/logoff) — successfully located a fresh `Event 4624` ("An account was successfully logged on") entry.
- **Event Viewer → Windows Logs → System**: Confirmed log is active (401 total events at time of check). Filtering for Event ID `7036` (service state change) returned no results — see Problems section below for root cause.

---

## 5. Safe Test Events Generated

### Ubuntu
| Action | Command | Result |
|---|---|---|
| SSH service restart | `sudo systemctl restart ssh` | Service stopped and restarted cleanly (SIGTERM → clean stop → start), confirmed via `journalctl -u ssh` |
| Log review | `sudo journalctl -u ssh --since "10 minutes ago"` | Showed sshd listening on `0.0.0.0:22` and `:::22` after restart |

### Windows
| Action | Method | Result |
|---|---|---|
| File creation | Created `test file` (Text Document, 0 KB) on Desktop | Confirmed in File Explorer, timestamped 23-08-2026 20:37 |
| Login/logout | Signed out and back into SOC-Windows10 | Confirmed via Event Viewer — Event ID 4624 logged at 20:50:18 |
| Service restart (Print Spooler) | Services → Print Spooler → Restart | Action performed; corresponding Event ID 7036 could not be located in System log — see Problems section |

---

## 6. Problems Encountered

1. **No internet connectivity on either endpoint.**
   Both VMs are attached to a VirtualBox Internal Network (`intnet`), which is isolated with no default gateway configured. This caused `ping 8.8.8.8` failures on both machines and DNS resolution errors during `apt update` on Ubuntu. **This is expected behavior for the current lab network design**, not a misconfiguration — flagged here for visibility, no action taken.

2. **SSH service restarted twice in quick succession** (17:43:47 and 17:43:50) on SOC-Ubuntu-Web. Both restarts completed cleanly (SIGTERM → clean stop/start), but the cause of the second restart is unclear — possibly a duplicate command execution. No functional impact; SSH came up healthy both times.

3. **Kernel soft lockup warning on SOC-Ubuntu-Web:**
   `watchdog: BUG: soft lockup - CPU#1 stuck for 337s`
   Observed once during testing. The system recovered and remained responsive afterward. Noted for visibility; may warrant monitoring if it recurs, since this is exactly the kind of anomaly Wazuh should surface.

4. **SOC-Ubuntu-Web booted into GRUB recovery mode** at one point during testing (recovery menu with "Drop to root shell prompt" option observed). Cause not confirmed — may be related to the soft lockup above, or an unrelated interruption. System was returned to normal boot without further issue. Flagged for awareness; recommend monitoring for recurrence once Wazuh is active.

5. **VM clock drift on SOC-Windows10.** The guest VM's clock was found to be running approximately 3 days behind the host machine's real time (VM showed 23-08-2026 21:10 while host showed 26-08-2026 17:35). This caused the System log to appear to have a stale "most recent" entry and prevented confirmation of the Event ID 7036 (Print Spooler restart) test event within the expected timeframe. Root cause is likely VirtualBox Guest Additions time-sync not running or the VM being resumed from a stale snapshot. **Not yet fixed** — recommended for follow-up: enable/reinstall Guest Additions time sync or manually correct the clock before Wazuh agent installation, since accurate timestamps are essential for correlating SOC events.

---

## 7. Summary

| Deliverable | Status |
|---|---|
| Windows endpoint verified | ✅ |
| Ubuntu endpoint verified | ✅ |
| IP/hostname information | ✅ |
| Windows logs verified | ✅ (Security confirmed; System log timestamp issue noted) |
| Ubuntu logs verified | ✅ |
| Safe test events generated | ✅ (Windows Print Spooler event unconfirmed due to clock drift) |
| Screenshots | ✅ |
| Problems documented | ✅ |

Both endpoints are functionally ready for Wazuh agent installation (Task 2). The internal network isolation and Windows clock drift should be kept in mind when configuring agent-to-manager connectivity and reviewing event timestamps going forward.


## Publication note
This is the existing August report with identifying hostname/MAC values removed. It records the historical environment, not the December topology. Screenshots were reported as collected in the original; they are not bundled here.
