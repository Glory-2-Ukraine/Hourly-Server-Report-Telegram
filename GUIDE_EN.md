# Hourly Server Status Report → Telegram
### Engineering Guide for New Technologists

> **Skill level:** Beginner–Intermediate | **Time to complete:** 2–4 hours  
> **OS:** Ubuntu/Debian Linux | **Language:** Python 3.8+

---

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Step 1 — Create Your Telegram Bot](#step-1--create-your-telegram-bot)
4. [Step 2 — Set Up the Project](#step-2--set-up-the-project)
5. [Step 3 — Install Dependencies](#step-3--install-dependencies)
6. [Step 4 — Configure Environment Variables](#step-4--configure-environment-variables)
7. [Step 5 — Write the Metric Collectors](#step-5--write-the-metric-collectors)
8. [Step 6 — Write the Main Report Script](#step-6--write-the-main-report-script)
9. [Step 7 — Test Manually](#step-7--test-manually)
10. [Step 8 — Schedule with Cron](#step-8--schedule-with-cron)
11. [Step 9 — Tailscale & OpenVPN Health Checks](#step-9--tailscale--openvpn-health-checks)
12. [Step 10 — 24-Hour Network Traffic with vnstat](#step-10--24-hour-network-traffic-with-vnstat)
13. [Common Errors & Fixes](#common-errors--fixes)
14. [What Else to Report](#what-else-to-report)
15. [Security Best Practices](#security-best-practices)

---

## Overview

This guide walks you through building an automated pipeline that:

1. Collects system metrics every hour
2. Formats them into a readable Telegram message
3. Sends the report automatically via cron

**Final report includes:**
- CPU usage (%)
- Memory & swap usage
- Disk usage per mount point
- Top 10 running processes (by CPU)
- Network I/O statistics
- 24-hour network traffic summary
- Tailscale VPN status
- OpenVPN status
- System uptime & load averages
- Failed systemd services

---

## Prerequisites

Before starting, confirm the following:

```bash
# Check Python version (need 3.8+)
python3 --version

# Check pip is available
pip3 --version

# Check you have sudo access
sudo whoami
```

**Required packages to install on the OS:**
```bash
sudo apt update
sudo apt install -y python3-pip vnstat curl
```

**Tailscale** (if not already installed):
```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

---

## Step 1 — Create Your Telegram Bot

### 1.1 Open BotFather

1. Open Telegram
2. Search for `@BotFather`
3. Send: `/newbot`
4. Follow the prompts — give your bot a name and username
5. BotFather will reply with a token that looks like:
   ```
   1234567890:ABCdefGHIjklMNOpqrSTUvwxYZ
   ```
   **Save this token. You will need it shortly.**

### 1.2 Get Your Chat ID

1. Send any message to your new bot
2. Open this URL in a browser (replace YOUR_TOKEN):
   ```
   https://api.telegram.org/botYOUR_TOKEN/getUpdates
   ```
3. Look for `"chat":{"id":` in the JSON response
4. The number after `"id":` is your **Chat ID**

Example response to look for:
```json
"chat": {
  "id": 123456789,
  "type": "private"
}
```

> **Tip:** If getUpdates returns `{"ok":true,"result":[]}` (empty), your bot hasn't received any messages yet. Send `/start` to your bot and try again.

---

## Step 2 — Set Up the Project

```bash
# Create project directory
mkdir -p /opt/server-report
cd /opt/server-report

# Create subdirectory structure
mkdir -p collectors notifiers

# Create empty files
touch main.py
touch collectors/__init__.py
touch collectors/system_metrics.py
touch collectors/vpn_health.py
touch collectors/network_traffic.py
touch notifiers/__init__.py
touch notifiers/telegram.py
touch .env
touch .gitignore
```

**Add to .gitignore immediately** (before you ever run git init):
```bash
cat > .gitignore << 'EOF'
.env
*.log
__pycache__/
*.pyc
.DS_Store
venv/
EOF
```

> ⚠️ **Critical:** The `.env` file will contain your Telegram token. Never commit it to Git. Add `.gitignore` first — always.

### Create the Virtual Environment

A virtual environment keeps this project's Python packages completely isolated from the rest of the system. This prevents version conflicts, makes the project reproducible, and means you never need `sudo` to install packages.

```bash
# Make sure python3-venv is available
sudo apt install -y python3-venv

# Create the virtual environment inside the project folder
cd /opt/server-report
python3 -m venv venv
```

This creates a `venv/` folder containing its own Python interpreter and pip. You **activate** it whenever you want to work on this project:

```bash
# Activate (your prompt will change to show "(venv)")
source venv/bin/activate

# Deactivate when you are done working
deactivate
```

> 💡 **Rule of thumb:** Any time you `cd` into this project to run or edit it, activate the venv first. The cron job handles this automatically — see Step 8.

---

## Step 3 — Install Dependencies

Make sure the virtual environment is active before installing (your prompt should show `(venv)`):

```bash
source /opt/server-report/venv/bin/activate
pip install psutil requests python-dotenv
```

Notice we use `pip` (not `pip3`) inside the venv — the venv's pip always points to the correct Python automatically.

**Save the dependency list** so anyone can recreate the environment exactly:
```bash
pip freeze > requirements.txt
```

To install from `requirements.txt` on a new machine:
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**What each package does:**

| Package | Purpose |
|---------|---------|
| `psutil` | Reads CPU, memory, disk, and process data from the OS |
| `requests` | Sends HTTP requests to the Telegram API |
| `python-dotenv` | Loads secret config from a `.env` file |

### Verify installation:
```bash
python -c "import psutil, requests, dotenv; print('All packages OK')"
```

---

## Step 4 — Configure Environment Variables

```bash
nano /opt/server-report/.env
```

Add these two lines (use your actual values):
```
TELEGRAM_TOKEN=1234567890:ABCdefGHIjklMNOpqrSTUvwxYZ
TELEGRAM_CHAT_ID=123456789
```

Save and close (`Ctrl+O`, `Enter`, `Ctrl+X` in nano).

```bash
# Lock down permissions — only your user can read this file
chmod 600 /opt/server-report/.env
```

---

## Step 5 — Write the Metric Collectors

### 5.1 System Metrics (`collectors/system_metrics.py`)

```python
import psutil
import os
from datetime import datetime, timedelta

def get_cpu():
    """Returns CPU usage percentage over 1 second interval."""
    return psutil.cpu_percent(interval=1)

def get_memory():
    """Returns RAM and swap usage as dictionaries."""
    ram = psutil.virtual_memory()
    swap = psutil.swap_memory()
    return {
        "ram_total_gb": round(ram.total / (1024**3), 1),
        "ram_used_gb": round(ram.used / (1024**3), 1),
        "ram_percent": ram.percent,
        "swap_total_gb": round(swap.total / (1024**3), 1),
        "swap_used_gb": round(swap.used / (1024**3), 1),
        "swap_percent": swap.percent,
    }

def get_disk():
    """Returns disk usage for all real mount points."""
    results = []
    for part in psutil.disk_partitions():
        if part.fstype == "":
            continue  # skip virtual/pseudo filesystems
        try:
            usage = psutil.disk_usage(part.mountpoint)
            results.append({
                "mount": part.mountpoint,
                "total_gb": round(usage.total / (1024**3), 1),
                "used_gb": round(usage.used / (1024**3), 1),
                "percent": usage.percent,
            })
        except PermissionError:
            pass
    return results

def get_top_processes(n=10):
    """Returns top N processes sorted by CPU usage."""
    procs = []
    for proc in psutil.process_iter(['pid', 'name', 'cpu_percent', 'memory_percent']):
        try:
            procs.append(proc.info)
        except (psutil.NoSuchProcess, psutil.AccessDenied):
            pass
    # Sort by CPU usage, descending
    procs.sort(key=lambda x: x['cpu_percent'] or 0, reverse=True)
    return procs[:n]

def get_network_io():
    """Returns total bytes sent/received since boot."""
    net = psutil.net_io_counters()
    return {
        "bytes_sent_gb": round(net.bytes_sent / (1024**3), 2),
        "bytes_recv_gb": round(net.bytes_recv / (1024**3), 2),
        "packets_sent": net.packets_sent,
        "packets_recv": net.packets_recv,
    }

def get_uptime():
    """Returns system uptime as a human-readable string."""
    boot_time = datetime.fromtimestamp(psutil.boot_time())
    uptime_delta = datetime.now() - boot_time
    days = uptime_delta.days
    hours, remainder = divmod(uptime_delta.seconds, 3600)
    minutes, _ = divmod(remainder, 60)
    return f"{days}d {hours}h {minutes}m"

def get_load_averages():
    """Returns 1, 5, and 15 minute load averages."""
    load = os.getloadavg()
    return {"1min": round(load[0], 2), "5min": round(load[1], 2), "15min": round(load[2], 2)}
```

### 5.2 VPN Health (`collectors/vpn_health.py`)

```python
import subprocess

def check_tailscale():
    """
    Checks Tailscale status.
    Returns dict with: running (bool), ip (str), peer_count (int), warnings (list)
    """
    result = {"running": False, "ip": "unknown", "peer_count": 0, "warnings": []}
    try:
        output = subprocess.check_output(
            ["tailscale", "status"],
            stderr=subprocess.STDOUT,
            timeout=10,
            text=True
        )
        lines = output.strip().split("\n")
        # First line is this machine's own status
        if lines:
            parts = lines[0].split()
            if parts:
                result["ip"] = parts[0]
        # Count peer lines (all lines after the first with an IP)
        result["peer_count"] = sum(1 for l in lines[1:] if l.strip())
        result["running"] = True

        # Check for warning messages
        if "Tailscale can't reach" in output:
            result["warnings"].append("DNS unreachable")
        if "offline" in output.lower():
            result["warnings"].append("Some peers offline")

    except subprocess.CalledProcessError as e:
        result["warnings"].append(f"tailscale error: {e.output}")
    except FileNotFoundError:
        result["warnings"].append("tailscale not installed")
    except subprocess.TimeoutExpired:
        result["warnings"].append("tailscale timed out")
    return result

def check_openvpn():
    """
    Checks OpenVPN systemd service status.
    Returns dict with: running (bool), service_name (str)
    """
    result = {"running": False, "service_name": "unknown"}
    try:
        # Try to find any active openvpn service
        output = subprocess.check_output(
            ["systemctl", "list-units", "--type=service", "--state=active", "--no-pager"],
            text=True, timeout=10
        )
        openvpn_services = [l for l in output.splitlines() if "openvpn" in l.lower()]
        if openvpn_services:
            result["running"] = True
            result["service_name"] = openvpn_services[0].split()[0]
        else:
            # Check if service exists but is stopped
            check = subprocess.run(
                ["systemctl", "is-active", "openvpn"],
                capture_output=True, text=True, timeout=10
            )
            result["running"] = check.stdout.strip() == "active"
            result["service_name"] = "openvpn"
    except Exception as e:
        result["service_name"] = f"check failed: {e}"
    return result
```

### 5.3 Network Traffic (`collectors/network_traffic.py`)

```python
import subprocess

def get_vnstat_summary():
    """
    Gets 24-hour network traffic summary using vnstat.
    Returns a formatted string, or an error message.
    """
    try:
        output = subprocess.check_output(
            ["vnstat", "--oneline"],
            text=True, timeout=10
        ).strip()
        # vnstat --oneline format: version;card;date;rx;tx;total;avg rate
        parts = output.split(";")
        if len(parts) >= 6:
            return {
                "interface": parts[1],
                "rx_today": parts[3],
                "tx_today": parts[4],
                "total_today": parts[5],
            }
    except FileNotFoundError:
        return {"error": "vnstat not installed — run: sudo apt install vnstat"}
    except subprocess.CalledProcessError:
        return {"error": "vnstat error — run: sudo vnstat --create -i eth0"}
    except Exception as e:
        return {"error": str(e)}
    return {"error": "Could not parse vnstat output"}
```

---

## Step 6 — Write the Main Report Script

### `notifiers/telegram.py`

```python
import requests
import os

def send_message(text):
    """Sends a message to the configured Telegram chat."""
    token = os.environ.get("TELEGRAM_TOKEN")
    chat_id = os.environ.get("TELEGRAM_CHAT_ID")

    if not token or not chat_id:
        raise ValueError("TELEGRAM_TOKEN and TELEGRAM_CHAT_ID must be set in .env")

    url = f"https://api.telegram.org/bot{token}/sendMessage"

    # Telegram has a 4096 character limit per message
    # Split into chunks if needed
    MAX_LEN = 4000
    chunks = [text[i:i+MAX_LEN] for i in range(0, len(text), MAX_LEN)]

    for chunk in chunks:
        resp = requests.post(url, json={
            "chat_id": chat_id,
            "text": chunk,
            "parse_mode": "HTML"
        }, timeout=15)
        resp.raise_for_status()
```

### `main.py`

```python
#!/usr/bin/env python3
"""
Hourly Server Status Report
Collects system metrics and sends them to Telegram.
"""

import os
import sys
import logging
from dotenv import load_dotenv

# Load .env before importing notifiers (they read env vars)
load_dotenv("/opt/server-report/.env")

from collectors.system_metrics import (
    get_cpu, get_memory, get_disk,
    get_top_processes, get_network_io,
    get_uptime, get_load_averages
)
from collectors.vpn_health import check_tailscale, check_openvpn
from collectors.network_traffic import get_vnstat_summary
from notifiers.telegram import send_message

# Set up logging (writes to file AND prints to terminal)
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s",
    handlers=[
        logging.FileHandler("/var/log/server-report.log"),
        logging.StreamHandler()
    ]
)
log = logging.getLogger(__name__)


def emoji_bar(percent):
    """Returns a visual bar and status emoji based on a percentage."""
    if percent >= 90:
        icon = "🔴"
    elif percent >= 75:
        icon = "🟡"
    else:
        icon = "🟢"
    filled = int(percent / 10)
    bar = "█" * filled + "░" * (10 - filled)
    return f"{icon} {bar} {percent}%"


def build_report():
    """Collects all metrics and builds the report string."""
    sections = []

    # --- HEADER ---
    from datetime import datetime
    hostname = os.uname().nodename
    now = datetime.now().strftime("%Y-%m-%d %H:%M")
    sections.append(f"<b>📊 Server Report: {hostname}</b>\n🕐 {now}")

    # --- UPTIME & LOAD ---
    try:
        uptime = get_uptime()
        load = get_load_averages()
        sections.append(
            f"\n<b>⏱ Uptime &amp; Load</b>\n"
            f"Uptime: {uptime}\n"
            f"Load: {load['1min']} / {load['5min']} / {load['15min']} (1/5/15 min)"
        )
    except Exception as e:
        log.warning(f"Uptime/load failed: {e}")

    # --- CPU ---
    try:
        cpu = get_cpu()
        sections.append(f"\n<b>🖥 CPU</b>\n{emoji_bar(cpu)}")
    except Exception as e:
        log.warning(f"CPU collection failed: {e}")

    # --- MEMORY ---
    try:
        mem = get_memory()
        sections.append(
            f"\n<b>💾 Memory</b>\n"
            f"RAM:  {emoji_bar(mem['ram_percent'])}  ({mem['ram_used_gb']}GB / {mem['ram_total_gb']}GB)\n"
            f"Swap: {emoji_bar(mem['swap_percent'])}  ({mem['swap_used_gb']}GB / {mem['swap_total_gb']}GB)"
        )
    except Exception as e:
        log.warning(f"Memory collection failed: {e}")

    # --- DISK ---
    try:
        disks = get_disk()
        disk_lines = "\n".join(
            f"{d['mount']}: {emoji_bar(d['percent'])}  ({d['used_gb']}GB / {d['total_gb']}GB)"
            for d in disks
        )
        sections.append(f"\n<b>💿 Disk</b>\n{disk_lines}")
    except Exception as e:
        log.warning(f"Disk collection failed: {e}")

    # --- NETWORK I/O ---
    try:
        net = get_network_io()
        sections.append(
            f"\n<b>🌐 Network I/O (since boot)</b>\n"
            f"↑ Sent: {net['bytes_sent_gb']} GB ({net['packets_sent']:,} packets)\n"
            f"↓ Recv: {net['bytes_recv_gb']} GB ({net['packets_recv']:,} packets)"
        )
    except Exception as e:
        log.warning(f"Network I/O failed: {e}")

    # --- 24H TRAFFIC ---
    try:
        traffic = get_vnstat_summary()
        if "error" in traffic:
            sections.append(f"\n<b>📈 24h Traffic</b>\n⚠️ {traffic['error']}")
        else:
            sections.append(
                f"\n<b>📈 24h Traffic ({traffic['interface']})</b>\n"
                f"↑ TX: {traffic['tx_today']}\n"
                f"↓ RX: {traffic['rx_today']}\n"
                f"Total: {traffic['total_today']}"
            )
    except Exception as e:
        log.warning(f"vnstat failed: {e}")

    # --- TOP 10 PROCESSES ---
    try:
        procs = get_top_processes(10)
        proc_lines = "\n".join(
            f"{i+1:2}. {p['name'][:20]:<20} CPU: {p['cpu_percent']:5.1f}%  MEM: {p['memory_percent']:.1f}%"
            for i, p in enumerate(procs)
        )
        sections.append(f"\n<b>🔝 Top 10 Processes</b>\n<pre>{proc_lines}</pre>")
    except Exception as e:
        log.warning(f"Process list failed: {e}")

    # --- TAILSCALE ---
    try:
        ts = check_tailscale()
        status = "✅ Running" if ts["running"] else "🔴 Down"
        warn = " — ⚠️ " + ", ".join(ts["warnings"]) if ts["warnings"] else ""
        sections.append(
            f"\n<b>🔒 Tailscale VPN</b>\n"
            f"{status}{warn}\n"
            f"IP: {ts['ip']}  |  Peers: {ts['peer_count']}"
        )
    except Exception as e:
        log.warning(f"Tailscale check failed: {e}")

    # --- OPENVPN ---
    try:
        vpn = check_openvpn()
        status = "✅ Running" if vpn["running"] else "🔴 Down"
        sections.append(
            f"\n<b>🔐 OpenVPN</b>\n"
            f"{status} ({vpn['service_name']})"
        )
    except Exception as e:
        log.warning(f"OpenVPN check failed: {e}")

    return "\n".join(sections)


def main():
    log.info("Starting server report collection...")
    try:
        report = build_report()
        send_message(report)
        log.info("Report sent successfully.")
    except Exception as e:
        log.error(f"Report failed: {e}")
        sys.exit(1)


if __name__ == "__main__":
    main()
```

---

## Step 7 — Test Manually

```bash
cd /opt/server-report
source venv/bin/activate
python main.py
```

You should see log output and receive a Telegram message.

**If the message arrives:** ✅ Proceed to Step 8.  
**If there are errors:** See the [Common Errors & Fixes](#common-errors--fixes) section below.

---

## Step 8 — Schedule with Cron

Cron runs in a minimal shell environment where `source venv/bin/activate` does not work. The solution is to call the venv's Python **directly by its full path** — this has exactly the same effect as activating the venv, with no activation step needed.

```bash
# Open the crontab editor
crontab -e
```

Add this line at the bottom:
```
0 * * * * cd /opt/server-report && venv/bin/python main.py >> /var/log/server-report.log 2>&1
```

`venv/bin/python` is the venv's own interpreter — it already knows about all installed packages. You never need to activate for automated jobs.

This runs the script at minute `0` of every hour (e.g. 09:00, 10:00, 11:00...).

**Verify cron is running:**
```bash
# Check cron service
systemctl status cron

# Watch logs in real-time
tail -f /var/log/server-report.log
```

---

## Step 9 — Tailscale & OpenVPN Health Checks

### Tailscale — Additional Checks

```bash
# Manual check from command line
tailscale status

# Ping a peer to verify connectivity
tailscale ping <peer-hostname>

# Check if DNS is working through Tailscale
dig google.com @100.100.100.100
```

### OpenVPN — Service Management

```bash
# Check which openvpn services exist
systemctl list-units --type=service | grep openvpn

# Check specific service status
systemctl status openvpn@your-config-name

# View recent logs
journalctl -u openvpn@your-config-name -n 50

# Restart if needed
sudo systemctl restart openvpn@your-config-name
```

---

## Step 10 — 24-Hour Network Traffic with vnstat

### Initial Setup

```bash
# Install vnstat
sudo apt install vnstat

# Find your primary network interface name
ip link show

# Initialize vnstat database for your interface (common names: eth0, ens3, enp3s0)
sudo vnstat --create -i eth0

# Enable and start the service
sudo systemctl enable vnstat
sudo systemctl start vnstat
```

> **Note:** vnstat needs time to collect data. After initializing, wait at least 1 hour before traffic history is meaningful.

### Useful vnstat commands:

```bash
vnstat                    # Summary for all interfaces
vnstat -h                 # Hourly traffic for last 24 hours
vnstat -d                 # Daily totals
vnstat --oneline          # Machine-readable single line (used in the script)
```

---

## Common Errors & Fixes

### ❌ `ModuleNotFoundError: No module named 'psutil'`

**Cause:** psutil was not installed, or was installed for a different Python.

**Fix:**
```bash
pip3 install psutil requests python-dotenv
# If you are using python3 explicitly:
python3 -m pip install psutil requests python-dotenv
```

---

### ❌ `ValueError: TELEGRAM_TOKEN must be set`

**Cause:** The `.env` file is not being found, or the variable name is wrong.

**Fix:**
```bash
# Confirm the .env file exists and has content
cat /opt/server-report/.env

# Make sure there are no spaces around the = sign
# CORRECT:   TELEGRAM_TOKEN=abc123
# WRONG:     TELEGRAM_TOKEN = abc123

# Test manually
cd /opt/server-report
python3 -c "from dotenv import load_dotenv; import os; load_dotenv('.env'); print(os.environ.get('TELEGRAM_TOKEN'))"
```

---

### ❌ `requests.exceptions.HTTPError: 401 Unauthorized`

**Cause:** The Telegram token is incorrect or has been revoked.

**Fix:**
```bash
# Test the token directly
curl "https://api.telegram.org/botYOUR_TOKEN/getMe"
# Should return your bot's info

# If it returns {"ok":false,"error_code":401}: generate a new token via @BotFather
```

---

### ❌ `requests.exceptions.HTTPError: 400 Bad Request — chat not found`

**Cause:** The Chat ID is wrong, or you never started a conversation with the bot.

**Fix:**
1. Open Telegram and send `/start` to your bot
2. Re-run the getUpdates URL to get the correct chat ID:
   ```
   https://api.telegram.org/botYOUR_TOKEN/getUpdates
   ```
3. Update `TELEGRAM_CHAT_ID` in `.env`

---

### ❌ `FileNotFoundError: [Errno 2] No such file or directory: 'tailscale'`

**Cause:** Tailscale is not installed.

**Fix:**
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

---

### ❌ `PermissionError: [Errno 13] Permission denied: '/var/log/server-report.log'`

**Cause:** Your user does not have write access to `/var/log/`.

**Fix (Option A — use a log file in your home directory):**
```bash
# Change the log path in main.py from:
logging.FileHandler("/var/log/server-report.log")
# To:
logging.FileHandler("/home/YOUR_USER/server-report.log")
```

**Fix (Option B — create the log file with correct permissions):**
```bash
sudo touch /var/log/server-report.log
sudo chown $USER:$USER /var/log/server-report.log
```

---

### ❌ Cron runs but no Telegram message

**Cause:** Cron runs in a minimal environment — `source venv/bin/activate` does not work inside cron, and `python3` may resolve to the system Python which has no packages installed.

**Fix:** Always use the venv's full Python path in crontab:
```bash
# Correct crontab entry
0 * * * * cd /opt/server-report && venv/bin/python main.py >> /home/YOUR_USER/server-report.log 2>&1
```

Confirm the venv Python path exists:
```bash
ls -la /opt/server-report/venv/bin/python
```

---

### ❌ `vnstat: Error: Not enough data available yet`

**Cause:** vnstat was just initialized and has not collected enough data.

**Fix:** Wait at least 5 minutes after initialization. For the 24-hour view, you need at least 24 hours of data. The script handles this gracefully and will show a warning message instead of crashing.

---

### ❌ HTML entities appearing as raw text in Telegram

**Cause:** The `&` character in a hostname or label is not escaped.

**Fix:** In `main.py`, replace any raw `&` in user-facing strings with `&amp;`. The script already does this for "Uptime &amp; Load" — follow the same pattern.

---

## What Else to Report

Once the basic report is working, consider adding:

| Metric | How to Collect | Why It Matters |
|--------|---------------|----------------|
| Failed systemd services | `systemctl --failed --no-pager` | Catches silent crashes |
| Open file descriptors | `psutil.Process().open_files()` | Detects resource leaks |
| Last 5 SSH logins | `last -n 5` | Spots unauthorized access |
| Pending security updates | `apt list --upgradable 2>/dev/null \| grep security` | Keeps you patched |
| SSL cert expiry (days) | `openssl s_client` + parse | Prevents surprise outages |
| Docker container health | `docker ps --format` | Detects unhealthy containers |
| CPU temperature | `psutil.sensors_temperatures()` | Critical for bare metal |
| Last backup timestamp | Check your backup log file | Confirms backups ran |
| Firewall hit counts | `iptables -L -n -v` | Spots probes and attacks |

---

## Security Best Practices

1. **Never hardcode secrets.** Always use `.env` or environment variables.
2. **Set file permissions.** `chmod 600 .env` — only your user should read it.
3. **Rotate tokens periodically.** Revoke and regenerate your Telegram bot token every few months.
4. **Never commit `.env` to Git.** Verify `.gitignore` is in place before `git init`.
5. **Log locally.** Always write to a log file so you can debug failed reports.
6. **Use try/except around every collector.** One broken metric should never kill the whole report.
7. **Run the script as a non-root user.** Only specific commands (like `iptables`) need sudo — use sudoers entries for those.

---

*Part of the Glory-2-Ukraine infrastructure toolkit.*  
*Repository: https://github.com/Glory-2-Ukraine*

