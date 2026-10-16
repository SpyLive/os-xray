**English** | [Русский](README.ru.md)

# os-xray

[![Release](https://img.shields.io/github/v/release/SpyLive/os-xray)](https://github.com/SpyLive/os-xray/releases)
[![License](https://img.shields.io/github/license/SpyLive/os-xray)](https://github.com/SpyLive/os-xray/blob/develop/LICENSE)
[![Downloads](https://img.shields.io/github/downloads/SpyLive/os-xray/total)](https://github.com/SpyLive/os-xray/releases)
[![OPNsense](https://img.shields.io/badge/OPNsense-26.7.x-blue)](https://opnsense.org)
[![FreeBSD](https://img.shields.io/badge/FreeBSD-15.1%20amd64-red)](https://freebsd.org)

**Xray-core VPN plugin for OPNsense** — SpyLive compatibility fork v3.1.3

Xray-core + tun2socks — native VPN client for OPNsense with selective routing support. Xray outbound + tun2socks integration for OPNsense policy routing. VLESS share links can be imported into an outbound JSON object, or an outbound object can be edited manually.

---

## Features

- **Multi-instance support** — add, edit and delete multiple VPN instances from a bootgrid table
- **Per-instance status badges** — each instance row shows xray/tun2socks up/down status, auto-refreshed every 5 seconds
- **Import VLESS link inside dialog** — collapsible Import panel at the top of the instance edit dialog; Validate Config button in dialog footer; no separate import modal
- **Import VLESS link** — generates an Xray outbound object (including transport streamSettings such as xhttp, ws, grpc, h2 or kcp where present); the backend wraps it with the local SOCKS inbound and routing
- VLESS+REALITY import supports current flat Xray 26.x settings and legacy vnext compatibility; REALITY supports password/publicKey compatibility
- Tunnel management via GUI: **VPN → Xray**
- Auto-detects and imports existing xray-core and tun2socks configs during installation
- Compatible with OPNsense selective routing (Firewall Aliases + Rules + Gateway)
- **Start / Stop / Restart buttons** — manage the service directly from GUI without page reload
- **Validate Config button** — dry-run config through `xray -test` without stopping the service (in instance dialog footer)
- **Test Connection button** — verifies that xray-core is actually proxying traffic
- **Log tab** — Boot Log and Xray Core Log directly in GUI
- **Diagnostics tab** — TUN interface stats: IP, MTU, bytes, packets, process uptime, Ping RTT to VPN server; auto-refresh every 30 seconds
- **Copy Debug Info button** — collects diagnostics + logs into a modal for easy copy to issue reports
- **Bypass Networks** — configurable CIDR list of networks for direct routing (VPN bypass)
- **Watchdog** — automatic restart on xray-core or tun2socks crash (configurable)
- **Auto-start after reboot** — interface comes up automatically, no need to press Apply manually
- ACL permissions — GUI and API access only for authorized users with `page-vpn-xray` role

---

## Stack

```
xray-core (VLESS+Reality)
    ↓ SOCKS5 (default 127.0.0.1:10808, configurable)
tun2socks
    ↓ TUN interface proxytun2socks0
OPNsense Gateway PROXYTUN_GW
    ↓
Firewall Rules (selective routing)
```

---

## System Requirements

| Component  | Version                 |
|------------|-------------------------|
| OPNsense   | 26.7.x (tested target)   |
| FreeBSD    | 15.1 amd64              |
| xray-core  | 26.3.27 stable (pinned); 26.9.9 prerelease compatible candidate |
| tun2socks  | 2.7.0 (tested/pinned)    |

---

> **Version policy:** upstream GitHub currently marks Xray v26.3.27 as the latest stable release. Xray v26.9.9 is newer but marked prerelease and is bundled by 3x-ui v3.8.5. This firewall fork pins v26.3.27 by default until v26.9.9 completes OPNsense 26.7 integration testing.

## Installation

**Option 1 — via git clone (recommended)**

```sh
cd /tmp
git clone https://github.com/SpyLive/os-xray.git
cd os-xray
sh install.sh
```

**Option 2 — via archive**

```sh
fetch -o /tmp/os-xray-v5.tar https://github.com/SpyLive/os-xray/archive/refs/heads/develop.tar.gz
cd /tmp && tar xzf os-xray-v5.tar && cd os-xray-develop
sh install.sh
```

The installer automatically:

- Shows current and new plugin version and asks for confirmation
- Checks the tested binary matrix; installs missing pinned binaries after SHA-256 verification
- Does not silently follow GitHub `latest`; version changes are explicit and existing binaries are backed up before replacement
- Checks if the SOCKS5 port (default 10808) is already in use
- Finds existing configs and imports them into OPNsense (GUI fields are pre-filled)
- Copies all plugin files, restarts configd, clears caches
- Installs boot script for auto-start after reboot

Check installed version:
```sh
configctl xray version
```

---

## Updating an existing 3.x installation (configuration-preserving)

**Do not use `install.sh` for routine live upgrades.** It also performs first-install imports, legacy migrations, binary checks and legacy PID cleanup. For an already configured 3.x instance, use the separate `upgrade.sh` from the intended **release tag/main commit**, not a moving development branch.

**Required pre-upgrade precaution:** Perform a controlled OPNsense reboot **before running `upgrade.sh`**, preferably with virtualization platform console access and a backup. Wait for boot completion and confirm the selected VPN instance and TUN are healthy (`configctl xray statusall`, `ifconfig proxytun2socks0`) before proceeding. **Do not run the updater while TUN is blocked/stuck after Apply on an older plugin version.** Upgrading from that state has not been tested; a reboot is a precaution, not proof that every possible stuck-TUN condition will recover. Arrange alternate network management access before reboot because it interrupts VPN connectivity. If normal service does not recover after reboot, investigate rather than upgrading blindly.

Before updating, make an OPNsense/virtualization platform backup and retain an independent console or alternate management route. The updater backs up `/conf/config.xml` and existing plugin files under `/root/os-xray-upgrade-YYYYMMDD-HHMMSS/`. It replaces only plugin-owned files, leaves VPN binaries and current Xray/tun2socks processes running, reloads configd, and regenerates the watchdog cron registration. It does **not** run Apply. Updates from 1.x/2.x require a separate migration plan.

```sh
cd /root
git clone --branch main https://github.com/SpyLive/os-xray.git os-xray-main
cd os-xray-main
git rev-parse HEAD              # record and verify intended release commit
sh upgrade.sh
configctl xray statusall
ifconfig proxytun2socks0
crontab -l | grep 'xray watchdog'
```

For future upgrades in the same checkout, use `git fetch origin main && git checkout main && git pull --ff-only`, **review the commit and release notes**, then run `sh upgrade.sh`. Do not run `sh install.sh uninstall` as an upgrade step; it removes plugin files and stops VPN services. Restore from the backup and console if verification fails rather than restarting VPN blindly.

**Common TUN:** multiple profiles may be configured, but only one profile using `proxytun2socks0` may be Enabled. A second Enabled profile causes Apply to reject the configuration *before* stopping the active instance. Start cannot override a disabled profile.

---

## GUI Setup

Refresh browser (`Ctrl+F5`) → **VPN → Xray**

1. **Instances** tab → click **+** to open the instance dialog
   - Expand the **Import VLESS link** panel at the top of the dialog → paste link → **Parse & Fill**
     - The parsed link is converted into the **Outbound Config (JSON)** object using current Xray 26.x syntax.
   - *(Optional)* edit/paste a valid Xray **outbound object** manually. This is not a full top-level Xray config; the plugin supplies SOCKS inbound, direct outbound and routing.
   - *(Optional)* **Bypass Networks** field — specify networks that should bypass VPN (default: private networks 10/8, 172.16/12, 192.168/16)
   - **Validate Config** button (dialog footer) — validate config without restarting the service
2. **General** tab → check **Enable Xray** (and **Enable Watchdog** if desired)
3. Press **Apply**
4. **Test Connection** button — verify the tunnel is working (shows HTTP 200)

---

## Interface and Gateway

| Step | GUI Path | Value |
|------|----------|-------|
| Assign interface | Interfaces → Assignments | + Add: proxytun2socks0 |
| Enable and configure | Interfaces → \<name\> | Enable ✓, IPv4: Static, IP: `10.255.0.1/30` |
| **Prevent removal** | Interfaces → \<name\> | **Prevent interface removal ✓** |
| Create gateway | System → Gateways → Add | Gateway IP: `10.255.0.2`, Far Gateway ✓, Monitoring off ✓ |

> **Important:** the **Prevent interface removal** checkbox is mandatory — without it, OPNsense may remove the interface from config on reboot if tun2socks hasn't created it yet.

---

## Selective Routing

- **Firewall → Aliases** — create a list of IPs/networks/domains for VPN routing
- **Firewall → Rules → LAN** — add rule: Source = LAN net, Destination = alias, Gateway = PROXYTUN_GW

Do not enable MSS clamping or reduce MTU by default. Measure PMTU/fragmentation first and change MTU/MSS only if the target path demonstrates a problem.

---

## Source NAT integration (verify on OPNsense 26.7)

Without this, traffic through the tunnel won't be NATed and won't get past the VPN server.

**Firewall → NAT → Source NAT (Outbound)**

Add the Source NAT rule appropriate for the TUN interface. OPNsense 26.7 migrated the old Outbound NAT UI to **Source NAT (Outbound)**. Verify the generated PF rule on the target firewall during integration testing:

| Field | Value |
|-------|-------|
| Interface | PROXYTUN (proxytun2socks0) |
| TCP/IP Version | IPv4 |
| Protocol | any |
| Source address | LAN net |
| Source port | any |
| Destination address | any |
| Destination port | any |
| Translation / target | Interface address |

> **Integration note:** this rule is retained from the upstream design, but its exact necessity/translation behavior with tun2socks must be verified on OPNsense 26.7 using `pfctl` and packet captures before it is treated as a universal requirement.

---

## Auto-start After Reboot

After reboot, the `proxytun2socks0` interface comes up automatically — xray and tun2socks start, the interface gets an IP, firewall rules are reloaded. No need to press Apply manually.

Works through two mechanisms with double-start protection (flock):
- **`xray_configure_do()`** — boot hook (priority 10), starts processes early in boot
- **`/usr/local/etc/rc.syshook.d/start/50-xray`** — final script, brings up the interface and applies routing/firewall when OPNsense is fully loaded

Log saved to `/tmp/xray_syshook.log` (append mode, rotated at 50 KB).

---

## Watchdog

When **Enable Watchdog** is on, cron checks xray-core and tun2socks every minute. If either process crashes, both are restarted automatically. Events are logged to `/var/log/xray-watchdog.log` (rotation: 3 files, 100 KB each).

Watchdog does not restart the service if it was stopped manually via the **Stop** button or **Apply** with Enable unchecked.

---

## Stopping the Service

When stopping (`Stop` in GUI or `Apply` with Enable unchecked):
1. Stops tun2socks — on FreeBSD its NativeTun close path normally destroys the cloned TUN; the plugin also removes a stale TUN explicitly after stop
2. Stops xray-core
3. Sets intentional stop flag — watchdog won't restart the service

---

## Uninstall

```sh
cd /root/os-xray-main
sh install.sh uninstall
```

---

## Troubleshooting

### Step-by-Step Diagnostics

Run these commands in order. Each step narrows down the problem:

```sh
# Step 1 — Plugin and binaries
configctl xray version
ls -la /usr/local/bin/xray-core /usr/local/tun2socks/tun2socks
/usr/local/bin/xray-core version          # production default: 26.3.27 stable

# Step 2 — Service status
configctl xray status                      # JSON: xray_core + tun2socks status
ps aux | grep -E 'xray|tun2socks'         # actual processes

# Step 3 — Config validation
configctl xray validate                    # dry-run without restart
# or directly:
/usr/local/bin/xray-core run -test -c /usr/local/etc/xray-core/config-<INSTANCE_UUID>.json

# Step 4 — Network
ifconfig proxytun2socks0                   # TUN interface: UP + inet address?
netstat -rn | grep proxytun               # routing table entry?
curl --socks5 127.0.0.1:10808 -s -o /dev/null -w "%{http_code}" https://1.1.1.1 --max-time 10
# 200 = tunnel works, 000 = no connection

# Step 5 — Firewall
pfctl -sr | grep proxytun                 # firewall rules for TUN?
pfctl -sn | grep proxytun                 # NAT rules for TUN?

# Step 6 — Logs (most recent errors)
tail -30 /var/log/xray-core.log
cat /tmp/xray_syshook.log
tail -20 /var/log/xray-watchdog.log

# Step 7 — Configs
cat /usr/local/etc/xray-core/config-<INSTANCE_UUID>.json
cat /usr/local/tun2socks/config-<INSTANCE_UUID>.yaml
```

---

### Error Reference — All Plugin Error Messages

#### Start/Stop Errors

| Error Message | Cause | Solution |
|---|---|---|
| `xray-core not found at /usr/local/bin/xray-core` | Binary missing | Install xray-core (see Manual Binary Installation below) |
| `tun2socks not found at /usr/local/tun2socks/tun2socks` | Binary missing | Install tun2socks (see below) |
| `Xray is disabled in config` | Enable not checked | GUI → General → Enable Xray ✓ → Apply |
| `Another start is already in progress (lock held)` | Parallel start, lock file held | Wait 30s. If persists: `echo 'Inspect lock owner first; do not remove active lock files'` |
| `ERROR: Failed to start Xray services` | xray-core or tun2socks crashed on start | Check `/var/log/xray-core.log` for details |
| `No config found in config.xml` | GUI fields empty | Import VLESS link or fill fields manually → Apply |

#### Config Validation Errors

| Error Message | Cause | Solution |
|---|---|---|
| `ERROR: config validation failed` + xray output | Invalid xray-core config | See xray output below the error for specifics |
| `ERROR: custom_config is empty` | Custom mode selected but textarea empty | Paste config.json into Custom Config field |
| `ERROR: custom_config is not valid JSON` | Malformed JSON in custom config | Validate JSON (check commas, brackets, quotes) |
| `ERROR: Cannot create temp file for validation` | /tmp full or permission issue | `df /tmp` to check disk space |
| `ERROR: config file not found after write` | Write failed | Check `/usr/local/etc/xray-core/` permissions |

#### xray-core Validation Errors (from `xray -test`)

| xray-core Output | Cause | Solution |
|---|---|---|
| `invalid user id` | Malformed UUID | Check UUID format: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` |
| `unknown transport protocol: xhttp` | xray-core < 24.x doesn't know xhttp | Upgrade xray-core to 24.x+ or plugin will auto-normalize to splithttp |
| `REALITY only supports TCP, H2, gRPC and DomainSocket` | Unsupported transport+security combo | Use Custom Config mode for non-TCP Reality, or change transport/security |
| `failed to dial` | VPN server unreachable | Check server address and port, test with `ping` or `nc -zv host port` |
| `address already in use` | SOCKS5 port occupied | `sockstat -4l \| grep 10808` — change port in GUI or stop conflicting process |
| `unknown config format` | Config file has wrong extension | Should not happen in v3.0.0+ (fixed in v1.9.1) |

#### Network Warnings

| Warning | Cause | Impact |
|---|---|---|
| `WARNING: Cannot read lo0 interface` | lo0 interface issue (very rare) | SOCKS5 listen on 127.0.0.1 may not work |
| `WARNING: Failed to add lo0 alias` | lo0 alias already exists or permission issue | Usually harmless — alias may already be set |

---

### VPN → Xray Menu Not Showing

```sh
# Clear OPNsense menu cache
rm -f /var/lib/php/tmp/opnsense_menu_cache.xml
# Then Ctrl+F5 in browser

# If still missing, verify plugin files exist:
ls /usr/local/opnsense/mvc/app/models/OPNsense/Xray/Menu/Menu.xml
ls /usr/local/opnsense/mvc/app/controllers/OPNsense/Xray/IndexController.php
```

---

### Tunnel Won't Start

```sh
# Run start manually to see full output:
/usr/local/opnsense/scripts/Xray/xray-service-control.php start

# If no output, check if enabled:
configctl xray status

# If "disabled in config":
# GUI → General → Enable Xray ✓ → Apply

# Validate config separately:
/usr/local/bin/xray-core -test -c /usr/local/etc/xray-core/config-<INSTANCE_UUID>.json
```

---

### Service "stopped" After Reboot

Xray auto-starts on boot if `General → Enable Xray` is checked. If it doesn't:

```sh
# 1. Check boot log
cat /tmp/xray_syshook.log

# 2. Check boot scripts exist and are executable
ls -la /usr/local/etc/rc.syshook.d/start/50-xray
ls -la /usr/local/etc/inc/plugins.inc.d/xray.inc

# 3. Check if stopped flag is set (prevents auto-start)
ls -la /var/run/xray_stopped_<INSTANCE_UUID>.flag
# If present, remove it:
echo 'Do not remove intentional stop flags; use Enable and Start in GUI'

# 4. Start manually
configctl xray start
```

---

### Apply / Start / Stop Not Working ("No response from configd")

```sh
# 1. Check configd is running
service configd status

# 2. If not running, start it
service configd start

# 3. Check for stuck lock file
ls -la /var/run/xray_start_<INSTANCE_UUID>.lock
# If older than 1 minute:
echo 'Inspect lock owner first; do not remove active lock files'

# 4. Check for stuck PHP process
ps aux | grep xray-service-control
# Kill if older than 2 minutes:
echo 'Inspect process and parent first; do not kill an active controller'

# 5. Restart configd and retry
service configd restart
# Wait 3 seconds, then try GUI again

# 6. Check configd log for errors
tail -20 /var/log/system/latest.log
```

---

### Sites Won't Load Through VPN

**Symptom:** `curl --socks5` returns 200, but browser/LAN clients can't reach sites through VPN.

**Cause:** Missing Outbound NAT rule on TUN interface.

```sh
# Verify NAT rules exist for proxytun:
pfctl -sn | grep proxytun

# If empty — add Outbound NAT rule (see Outbound NAT section above)
```

**Other causes:**
```sh
# DNS not resolving through tunnel?
# Try IP directly:
curl --socks5 127.0.0.1:10808 -s https://1.1.1.1 --max-time 10

# If IP works but domain doesn't — DNS issue
# Check DNS settings in GUI → System → General → DNS

# MTU too high? Try lowering:
# GUI → Instance → MTU → 1400 (default is 1500)
```

---

### TUN Interface Issues

```sh
# Interface doesn't exist
ifconfig proxytun2socks0
# "does not exist" → tun2socks not running or crashed

# Check tun2socks process
ps aux | grep tun2socks
# If not running:
configctl xray start

# Interface exists but no IP
ifconfig proxytun2socks0
# If no "inet" line → syshook didn't assign IP
# Run manually:
ifconfig proxytun2socks0 10.255.0.1/30 up

# Interface UP but no traffic (Ibytes/Obytes = 0)
netstat -ibn | grep proxytun2socks0
# Check routing: is traffic going through this interface?
netstat -rn | grep proxytun
# If no routing entry → gateway not configured or firewall rules missing

# Interface removed after reboot
# GUI → Interfaces → <TUN interface> → Prevent interface removal ✓
# This is mandatory! Without it, OPNsense removes the interface on boot
```

---

### Custom Config Mode Issues

```sh
# Config not applying in custom mode
# 1. Verify config_mode is set to "custom":
cat /usr/local/etc/xray-core/config-<INSTANCE_UUID>.json | head -5

# 2. Validate JSON syntax:
echo '<paste your json>' | python3 -m json.tool
# or:
configctl xray validate

# 3. Common JSON mistakes:
# - Trailing comma after last item in array/object
# - Single quotes instead of double quotes
# - Missing quotes around keys
# - Comments (// or /* */) — not allowed in JSON

# 4. xhttp transport on xray-core < 24.x:
/usr/local/bin/xray-core version
# If version starts with 1.x — plugin auto-normalizes xhttp→splithttp
# If still failing, upgrade xray-core to 24.x+
```

---

### Import VLESS Link Issues

```sh
# Import button does nothing / returns error
# 1. Check browser console (F12 → Console) for JS errors

# 2. Link must start with "vless://"
# Other protocols (vmess://, ss://) are not supported for import
# Use Custom Config mode and paste config.json manually

# 3. Link must have valid format:
# vless://UUID@HOST:PORT?params#name
# Required: UUID, HOST, PORT
# Optional: type, security, sni, fp, pbk, sid, flow, path, host, etc.

# 4. Port must be 1-65535, HOST must not be empty, UUID must not be empty

# 5. After import, press Apply to start the service!
```

---

### VLESS+Reality Connection Issues

```sh
# "failed to dial" in xray-core.log
# 1. Server reachable?
nc -zv <server_host> <server_port>
# or:
ping <server_host>

# 2. Wrong port?
# Check: GUI → Instance → Server Port

# 3. Reality handshake failure in log:
tail -50 /var/log/xray-core.log | grep -i reality
# Common causes:
# - Wrong PublicKey (pbk) — must match server's private key
# - Wrong ShortID (sid) — must match server config
# - Wrong SNI — must match server's allowed SNI list
# - Wrong fingerprint — try "chrome" (most compatible)
# - Clock skew — Reality is time-sensitive
#   ntpdate pool.ntp.org    # sync time
#   date                     # check current time

# 4. Server blocking your IP?
# Try from another network or check server logs
```

---

### Watchdog Issues

```sh
# Watchdog not restarting after crash
# 1. Is watchdog enabled?
# GUI → General → Enable Watchdog ✓

# 2. Is intentional stop flag set?
ls -la /var/run/xray_stopped_<INSTANCE_UUID>.flag
# If present — watchdog intentionally ignores. Remove to allow restart:
echo 'Do not remove intentional stop flags; use Enable and Start in GUI'

# 3. Is cron running watchdog?
crontab -l | grep xray
# Should show xray-watchdog.php entry

# 4. Check watchdog log
tail -30 /var/log/xray-watchdog.log
# "restart FAILED" → check xray-core.log for root cause

# Watchdog keeps restarting (restart loop)
# Root cause: xray-core or tun2socks crash immediately after start
# Fix the underlying issue first:
/usr/local/bin/xray-core -test -c /usr/local/etc/xray-core/config-<INSTANCE_UUID>.json
# Fix config, then watchdog will succeed
```

---

### xray-core Version Issues

```sh
# Check installed version
/usr/local/bin/xray-core version

# Version 1.x issues:
# - "xhttp" transport → not supported, use "splithttp" (plugin auto-normalizes)
# - REALITY + splithttp → NOT supported at all in 1.x
# - Some security features missing

# Upgrade to latest:
fetch -o /tmp/xray.zip https://github.com/XTLS/Xray-core/releases/latest/download/Xray-freebsd-64.zip
cd /tmp && unzip -o xray.zip xray
# Stop running instance first:
configctl xray stop
install -m 0755 /tmp/xray /usr/local/bin/xray-core
configctl xray start
/usr/local/bin/xray-core version    # verify
```

---

### Performance Issues

```sh
# High latency through tunnel
# 1. Check RTT to VPN server
ping -c 5 <server_host>
# GUI → Diagnostics tab shows Ping RTT

# 2. Check if tunnel is overloaded
netstat -ibn | grep proxytun2socks0
# Compare Ibytes/Obytes over time

# 3. Try lowering MTU
# GUI → Instance → MTU → 1400 (or 1300 for double encapsulation)

# 4. Check server load — the VPN server itself may be slow

# CPU/memory usage
ps aux | grep -E 'xray|tun2socks' | awk '{print $3, $4, $11}'
# Column 1 = %CPU, Column 2 = %MEM, Column 3 = process
# xray-core typically uses <5% CPU, ~30MB RAM
# tun2socks typically uses <3% CPU, ~15MB RAM
```

---

### Permission and File Issues

```sh
# Config files not writable
ls -la /usr/local/etc/xray-core/
ls -la /usr/local/tun2socks/
# config.json should be -rw-r----- (0640)
# Directories should be drwxr-x--- (0750)

# Fix permissions:
chmod 0640 /usr/local/etc/xray-core/config-<INSTANCE_UUID>.json
chmod 0750 /usr/local/etc/xray-core/

# Binary not executable
chmod 0755 /usr/local/bin/xray-core
chmod 0755 /usr/local/tun2socks/tun2socks

# PHP errors (GUI not loading, API returning 500)
tail -30 /var/lib/php/tmp/PHP_errors.log

# configd can't execute scripts
ls -la /usr/local/opnsense/scripts/Xray/
# All .php files should be executable (-rwxr-xr-x)
chmod 0755 /usr/local/opnsense/scripts/Xray/*.php
service configd restart
```

---

### Unexpected or stale processes

Do **not** run blanket `pkill` or delete all PID/lock files on a live router. Other profiles may be active. Diagnose process ownership and only perform a controlled stop/start from the GUI when an independent management path exists.

```sh
configctl xray statusall
ps -axww -o pid,ppid,stat,command | grep -E '[x]ray-core|[t]un2socks'
ls -l /var/run/xray_core_*.pid /var/run/tun2socks_*.pid 2>/dev/null
ifconfig proxytun2socks0
```

---

### DNS Issues Through VPN

```sh
# Symptom: IPs work, domains don't resolve

# 1. Test DNS through tunnel
curl --socks5 127.0.0.1:10808 -s https://1.1.1.1 --max-time 10    # IP — should work
curl --socks5 127.0.0.1:10808 -s https://google.com --max-time 10  # domain — fails?

# 2. DNS may be leaking outside the tunnel
# Check which DNS servers are configured:
cat /etc/resolv.conf

# 3. Force DNS through tunnel:
# OPNsense GUI → System → General → DNS Servers
# Add DNS server (e.g. 1.1.1.1) with Gateway = PROXYTUN_GW
# This routes DNS queries through the VPN tunnel

# 4. Alternatively, use xray-core's built-in DNS
# In Custom Config mode, add "dns" section to config.json:
# {"dns": {"servers": ["1.1.1.1", "8.8.8.8"]}}
```

---

### Selective Routing Not Working

```sh
# Traffic goes direct instead of through VPN

# 1. Check firewall rules exist
pfctl -sr | grep PROXYTUN
# Should see rules with gateway = PROXYTUN_GW

# 2. Check alias is populated
pfctl -t <alias_name> -T show
# Should list IPs/networks

# 3. Check gateway is up
netstat -rn | grep proxytun
# Should show gateway 10.255.0.2 through proxytun2socks0

# 4. Gateway marked as down?
# GUI → System → Gateways → Status
# If "down" — see Gateway Monitoring section

# 5. Rules order matters! VPN rule must be ABOVE the default allow rule
# GUI → Firewall → Rules → LAN
# Drag VPN rule above the "Default allow LAN" rule
```

---

### Gateway Monitoring Issues

```sh
# Gateway shows "down" even though tunnel works

# dpinger (OPNsense gateway monitor) uses ICMP
# xray-core doesn't respond to ICMP → dpinger always sees it as "down"

# Solution 1: Disable monitoring for this gateway
# GUI → System → Gateways → Edit PROXYTUN_GW
# Disable Gateway Monitoring ✓ (or set Monitor IP to empty)

# Solution 2: Set monitoring IP to a public IP reachable through tunnel
# GUI → System → Gateways → Edit PROXYTUN_GW
# Monitor IP: 1.1.1.1 (or any IP that responds to ping through VPN)
# Note: this may not work if xray-core drops ICMP
```

---

### Log Locations

| Log | Path | Contains | Rotation |
|---|---|---|---|
| Xray Core | `/var/log/xray-core.log` | xray-core and tun2socks stderr | 600 KB, 3 files |
| Boot | `/tmp/xray_syshook.log` | Auto-start, IP, firewall reload | 50 KB, in-script |
| Watchdog | `/var/log/xray-watchdog.log` | Crash detection, restarts | 100 KB, 3 files |
| PHP errors | `/var/lib/php/tmp/PHP_errors.log` | OPNsense PHP (GUI, API) | OPNsense managed |
| System | `/var/log/system/latest.log` | configd errors | OPNsense managed |

---

### All Plugin Commands

```sh
# Service management
configctl xray start                  # start xray-core + tun2socks
configctl xray stop                   # stop both services
configctl xray restart                # stop + start
configctl xray reconfigure            # called by Apply button (stop + start)

# Diagnostics
configctl xray status                 # JSON: service status
configctl xray version                # JSON: plugin version
configctl xray validate               # dry-run config validation
configctl xray testconnect            # curl test through SOCKS5 proxy
configctl xray ifstats                # JSON: TUN interface stats, uptime, RTT

# Logs
configctl xray log                    # last 150 lines of boot log
configctl xray xraylog                # last 200 lines of xray-core log

# Manual script execution (for debugging)
/usr/local/opnsense/scripts/Xray/xray-service-control.php start
/usr/local/opnsense/scripts/Xray/xray-service-control.php status
/usr/local/opnsense/scripts/Xray/xray-service-control.php validate
/usr/local/opnsense/scripts/Xray/xray-ifstats.php
/usr/local/opnsense/scripts/Xray/xray-testconnect.php

# System
ps aux | grep -E 'xray|tun2socks'    # running processes
ifconfig proxytun2socks0              # TUN interface
netstat -rn | grep proxytun           # routing table
netstat -ibn | grep proxytun          # interface traffic stats
sockstat -4l | grep 10808             # who's using SOCKS5 port
tail -f /var/log/xray-core.log        # live log monitoring
```

---

### Recovery and Reinstallation

For a routine 3.x update, use `sh upgrade.sh` (see above). **Do not uninstall, delete runtime flags, or purge generated configurations** as an upgrade shortcut. For major migrations or recovery, take a virtualization platform snapshot and full `/conf/config.xml` backup, then use an independent console to plan the migration.


---

## File Structure

```
os-xray/
├── install.sh
├── CHANGELOG.md
└── plugin/
    ├── +MANIFEST                               ← FreeBSD pkg metadata
    ├── etc/
    │   ├── inc/plugins.inc.d/
    │   │   └── xray.inc                        ← service registration, boot hook, cron watchdog
    │   ├── newsyslog.conf.d/
    │   │   └── xray.conf                       ← xray-core.log and xray-watchdog.log rotation
    │   └── rc.syshook.d/start/
    │       └── 50-xray                         ← auto-start after reboot
    ├── scripts/Xray/
    │   ├── xray-service-control.php            ← xray-core and tun2socks management
    │   ├── xray-watchdog.php                   ← watchdog: process check and restart
    │   ├── xray-ifstats.php                    ← TUN interface stats for Diagnostics
    │   └── xray-testconnect.php                ← SOCKS5 connection test
    ├── service/conf/actions.d/
    │   └── actions_xray.conf                   ← configd actions
    └── mvc/app/
        ├── models/OPNsense/Xray/
        │   ├── General.xml / General.php       ← model: enable, watchdog (v1.0.1)
        │   ├── Instance.xml / Instance.php     ← model: connection parameters (v1.0.5)
        │   ├── ACL/ACL.xml                     ← access control (page-vpn-xray)
        │   └── Menu/Menu.xml                   ← VPN → Xray menu item
        ├── controllers/OPNsense/Xray/
        │   ├── IndexController.php
        │   ├── forms/general.xml
        │   ├── forms/instance.xml
        │   └── Api/
        │       ├── GeneralController.php
        │       ├── InstanceController.php
        │       ├── ServiceController.php       ← start/stop/restart/status/version/log/validate/diagnostics/testconnect
        │       └── ImportController.php        ← VLESS link parser
        └── views/OPNsense/Xray/
            └── general.volt
```

---

## Manual Binary Installation

The installer will notify you if binaries are missing. Below are commands for manual installation.

**xray-core** — [github.com/XTLS/Xray-core/releases](https://github.com/XTLS/Xray-core/releases)
```sh
fetch -o /tmp/xray.zip https://github.com/XTLS/Xray-core/releases/latest/download/Xray-freebsd-64.zip
cd /tmp && unzip xray.zip xray
install -m 0755 /tmp/xray /usr/local/bin/xray-core
```

**tun2socks** — [github.com/xjasonlyu/tun2socks/releases](https://github.com/xjasonlyu/tun2socks/releases)
```sh
fetch -o /tmp/tun2socks.zip https://github.com/xjasonlyu/tun2socks/releases/latest/download/tun2socks-freebsd-amd64.zip
cd /tmp && unzip tun2socks.zip
mkdir -p /usr/local/tun2socks
install -m 0755 /tmp/tun2socks-freebsd-amd64 /usr/local/tun2socks/tun2socks
```

> The tun2socks filename after extraction may vary by version — check with `ls /tmp/tun2socks*`.

---

## Changelog

Full changelog in [CHANGELOG.md](CHANGELOG.md).

| Version | Changes |
|---------|---------|
| 3.0.1  | Fix multiple multi-instance bugs |
| 3.0.0  | Multi-instance (ArrayField), per-instance state in table, Import VLESS and Validate Config inside dialog, custom config use SOCKS5 from the form, rename uuid→vless_uuid, migrate into install.sh |
| 2.0.0   | Custom Config (wizard/custom), VLESS import with auto-generated config.json for any transport, xhttp↔splithttp normalization, xray-core version check on install |
| 1.10.0  | Version check on install, `configctl xray version`, API version endpoint, Outbound NAT in README |
| 1.9.3   | P1 bugfixes (implode, socks5_port, validate tempfile, dedup), Bypass Networks, Copy Debug Info, Ping RTT, Diagnostics auto-refresh |
| 1.9.2   | Fix tun2socks fatal error on stop, watchdog log rotation |
| 1.9.1   | Hotfix validate: xray -test syntax, .json extension for tempnam |
| 1.9.0   | Improved SOCKS5 Listen Address hint |
| 1.8.0   | Security audit: proc_kill, watchdog stopped flag, validate tempfile |
| 1.7.0   | Fix GUI blocking, ifstats bytes fix, 50-xray from do_start |
| 1.6.0   | BUG-5/9, Watchdog E1, Diagnostics E4, Validate Config E5 |
| 1.5.0   | Log rotation, Start/Stop/Restart buttons, Xray Core Log tab |
| 1.4.0   | Security audit P0-P2, xray-testconnect, flock, stderr to log |
| 1.3.0   | Model versioning, `+MANIFEST`, `Changelog.md` |
| 1.2.0   | Log tab, Test Connection button, 5s status interval |
| 1.1.0   | Robust install.sh: PHP config parsing, check_port, log rotation |
| 1.0.1   | Fixed loglevel, TUN destroy on stop, flock |
| 1.0.0   | ACL, UUID validation, ImportController sanitization |
| 0.9.0   | Initial release |

---

## License

BSD 2-Clause License

Copyright (c) 2026 Merkulov Pavel Sergeevich

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED.

---

## Author

Merkulov Pavel Sergeevich
February — March 2026

---

## Acknowledgements

- [XTLS/Xray-core](https://github.com/XTLS/Xray-core) — Xray-core and VLESS+Reality protocol
- [xjasonlyu/tun2socks](https://github.com/xjasonlyu/tun2socks) — tun2socks
- [OPNsense](https://opnsense.org) — open plugin architecture
- [yukh975](https://github.com/yukh975) — testing help
- [hohner36](https://github.com/hohner36) — testing and automation help
