# 📊 Hourly Server Status Report → Telegram
### Щогодинний звіт про стан сервера → Telegram

> Automated Linux server monitoring with Telegram delivery  
> Автоматизований моніторинг Linux-сервера з доставкою у Telegram

---

## What This Is / Що це таке

A Python-based monitoring pipeline that collects server metrics every hour and sends a formatted report to a Telegram bot.

Конвеєр на Python, який щогодини збирає метрики сервера та надсилає відформатований звіт до Telegram-бота.

**Metrics covered / Метрики:**
- 🖥 CPU, 💾 Memory/RAM, 💿 Disk usage
- 🌐 Network I/O + 24-hour traffic history (vnstat)
- 🔝 Top 10 running processes
- 🔒 Tailscale VPN health
- 🔐 OpenVPN service status
- ⏱ Uptime & load averages
- ❌ Failed systemd services

---

## Guides / Посібники

| Language | File |
|----------|------|
| 🇬🇧 English | [GUIDE_EN.md](./GUIDE_EN.md) |
| 🇺🇦 Ukrainian / Українська | [GUIDE_UA.md](./GUIDE_UA.md) |

Each guide includes:
- Complete step-by-step setup from zero
- All Python source code
- Common errors and how to fix them
- Security best practices
- Additional metrics to consider

---

## Quick Start / Швидкий старт

```bash
# Install dependencies
sudo apt install python3-pip vnstat curl
pip3 install psutil requests python-dotenv

# Set up project
mkdir -p /opt/server-report
cd /opt/server-report

# Configure credentials
echo "TELEGRAM_TOKEN=your_token_here" > .env
echo "TELEGRAM_CHAT_ID=your_chat_id_here" >> .env
chmod 600 .env

# Run manually to test
python3 main.py

# Schedule hourly via cron
crontab -e
# Add: 0 * * * * cd /opt/server-report && python3 main.py >> /var/log/server-report.log 2>&1
```

---

## Requirements / Вимоги

- Ubuntu/Debian Linux
- Python 3.8+
- Telegram bot token (via @BotFather)
- Tailscale (optional, for VPN health checks)
- OpenVPN (optional, for VPN health checks)

---

*Part of the Glory-2-Ukraine infrastructure toolkit.*  
*Частина інфраструктурного інструментарію Glory-2-Ukraine.*

