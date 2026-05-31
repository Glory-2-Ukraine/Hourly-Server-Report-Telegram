# Щогодинний звіт про стан сервера → Telegram
### Інженерний посібник для початківців-технологів

> **Рівень навичок:** Початковий–Середній | **Час виконання:** 2–4 години  
> **ОС:** Ubuntu/Debian Linux | **Мова:** Python 3.8+

---

## Зміст

1. [Огляд](#огляд)
2. [Попередні вимоги](#попередні-вимоги)
3. [Крок 1 — Створення Telegram-бота](#крок-1--створення-telegram-бота)
4. [Крок 2 — Налаштування проєкту](#крок-2--налаштування-проєкту)
5. [Крок 3 — Встановлення залежностей](#крок-3--встановлення-залежностей)
6. [Крок 4 — Налаштування змінних середовища](#крок-4--налаштування-змінних-середовища)
7. [Крок 5 — Написання збирачів метрик](#крок-5--написання-збирачів-метрик)
8. [Крок 6 — Написання головного скрипту звіту](#крок-6--написання-головного-скрипту-звіту)
9. [Крок 7 — Ручне тестування](#крок-7--ручне-тестування)
10. [Крок 8 — Планування через Cron](#крок-8--планування-через-cron)
11. [Крок 9 — Перевірка здоров'я Tailscale та OpenVPN](#крок-9--перевірка-здоровя-tailscale-та-openvpn)
12. [Крок 10 — Мережевий трафік за 24 години з vnstat](#крок-10--мережевий-трафік-за-24-години-з-vnstat)
13. [Типові помилки та способи їх виправлення](#типові-помилки-та-способи-їх-виправлення)
14. [Що ще варто моніторити](#що-ще-варто-моніторити)
15. [Найкращі практики безпеки](#найкращі-практики-безпеки)

---

## Огляд

Цей посібник допоможе вам побудувати автоматизований конвеєр, який:

1. Щогодини збирає системні метрики
2. Форматує їх у читабельне повідомлення Telegram
3. Автоматично надсилає звіт через cron

**Фінальний звіт включає:**
- Використання ЦП (%)
- Використання пам'яті та swap
- Використання диска за точками монтування
- Топ-10 запущених процесів (за ЦП)
- Статистика мережевого вводу/виводу
- Зведення мережевого трафіку за 24 години
- Стан VPN Tailscale
- Стан OpenVPN
- Час роботи системи та середні навантаження
- Невдалі служби systemd

---

## Попередні вимоги

Перед початком переконайтеся, що маєте наступне:

```bash
# Перевірте версію Python (потрібна 3.8+)
python3 --version

# Перевірте наявність pip
pip3 --version

# Перевірте наявність прав sudo
sudo whoami
```

**Необхідні пакети для встановлення в ОС:**
```bash
sudo apt update
sudo apt install -y python3-pip vnstat curl
```

**Tailscale** (якщо ще не встановлено):
```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

---

## Крок 1 — Створення Telegram-бота

### 1.1 Відкрийте BotFather

1. Відкрийте Telegram
2. Знайдіть `@BotFather`
3. Надішліть: `/newbot`
4. Дотримуйтесь підказок — дайте боту ім'я та нікнейм
5. BotFather відповість токеном, що виглядатиме так:
   ```
   1234567890:ABCdefGHIjklMNOpqrSTUvwxYZ
   ```
   **Збережіть цей токен. Він знадобиться вам незабаром.**

### 1.2 Отримайте ваш Chat ID

1. Надішліть будь-яке повідомлення своєму новому боту
2. Відкрийте цей URL у браузері (замініть YOUR_TOKEN):
   ```
   https://api.telegram.org/botYOUR_TOKEN/getUpdates
   ```
3. Знайдіть `"chat":{"id":` у відповіді JSON
4. Число після `"id":` — це ваш **Chat ID**

Приклад відповіді, яку треба знайти:
```json
"chat": {
  "id": 123456789,
  "type": "private"
}
```

> **Підказка:** Якщо getUpdates повертає `{"ok":true,"result":[]}` (порожній), ваш бот ще не отримав жодного повідомлення. Надішліть `/start` своєму боту та спробуйте знову.

---

## Крок 2 — Налаштування проєкту

```bash
# Створіть директорію проєкту
mkdir -p /opt/server-report
cd /opt/server-report

# Створіть структуру піддиректорій
mkdir -p collectors notifiers

# Створіть порожні файли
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

**Відразу додайте до .gitignore** (перш ніж запускати git init):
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

> ⚠️ **Критично:** Файл `.env` міститиме ваш токен Telegram. Ніколи не комітьте його до Git. Додайте `.gitignore` спочатку — завжди.

### Створення віртуального середовища

Віртуальне середовище тримає пакети Python цього проєкту повністю ізольованими від решти системи. Це запобігає конфліктам версій, робить проєкт відтворюваним і означає, що вам ніколи не потрібен `sudo` для встановлення пакетів.

```bash
# Переконайтеся, що python3-venv доступний
sudo apt install -y python3-venv

# Створіть віртуальне середовище всередині папки проєкту
cd /opt/server-report
python3 -m venv venv
```

Це створює папку `venv/` з власним інтерпретатором Python та pip. Ви **активуєте** його щоразу, коли хочете працювати над цим проєктом:

```bash
# Активація (ваш рядок запрошення зміниться на "(venv)")
source venv/bin/activate

# Деактивація, коли закінчили роботу
deactivate
```

> 💡 **Правило:** Щоразу, коли ви переходите до цього проєкту для запуску або редагування, спочатку активуйте venv. Завдання cron робить це автоматично — дивіться Крок 8.

---

## Крок 3 — Встановлення залежностей

Переконайтеся, що віртуальне середовище активоване перед встановленням (рядок запрошення має показувати `(venv)`):

```bash
source /opt/server-report/venv/bin/activate
pip install psutil requests python-dotenv
```

Зверніть увагу: всередині venv ми використовуємо `pip` (не `pip3`) — pip у venv завжди вказує на правильний Python автоматично.

**Збережіть список залежностей**, щоб будь-хто міг точно відтворити середовище:
```bash
pip freeze > requirements.txt
```

Для встановлення з `requirements.txt` на новій машині:
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**Призначення кожного пакету:**

| Пакет | Призначення |
|-------|------------|
| `psutil` | Зчитує дані ЦП, пам'яті, диска та процесів з ОС |
| `requests` | Надсилає HTTP-запити до API Telegram |
| `python-dotenv` | Завантажує секретну конфігурацію з файлу `.env` |

### Перевірка встановлення:
```bash
python -c "import psutil, requests, dotenv; print('Всі пакети OK')"
```

---

## Крок 4 — Налаштування змінних середовища

```bash
nano /opt/server-report/.env
```

Додайте ці два рядки (використовуйте власні значення):
```
TELEGRAM_TOKEN=1234567890:ABCdefGHIjklMNOpqrSTUvwxYZ
TELEGRAM_CHAT_ID=123456789
```

Збережіть і закрийте (`Ctrl+O`, `Enter`, `Ctrl+X` у nano).

```bash
# Обмежте права доступу — лише ваш користувач може читати цей файл
chmod 600 /opt/server-report/.env
```

---

## Крок 5 — Написання збирачів метрик

### 5.1 Системні метрики (`collectors/system_metrics.py`)

```python
import psutil
import os
from datetime import datetime, timedelta

def get_cpu():
    """Повертає відсоток використання ЦП за інтервал 1 секунда."""
    return psutil.cpu_percent(interval=1)

def get_memory():
    """Повертає використання RAM та swap у вигляді словників."""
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
    """Повертає використання диска для всіх реальних точок монтування."""
    results = []
    for part in psutil.disk_partitions():
        if part.fstype == "":
            continue  # пропустити псевдофайлові системи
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
    """Повертає топ N процесів, відсортованих за використанням ЦП."""
    procs = []
    for proc in psutil.process_iter(['pid', 'name', 'cpu_percent', 'memory_percent']):
        try:
            procs.append(proc.info)
        except (psutil.NoSuchProcess, psutil.AccessDenied):
            pass
    # Сортування за використанням ЦП, за спаданням
    procs.sort(key=lambda x: x['cpu_percent'] or 0, reverse=True)
    return procs[:n]

def get_network_io():
    """Повертає загальну кількість байтів, надісланих/отриманих з моменту завантаження."""
    net = psutil.net_io_counters()
    return {
        "bytes_sent_gb": round(net.bytes_sent / (1024**3), 2),
        "bytes_recv_gb": round(net.bytes_recv / (1024**3), 2),
        "packets_sent": net.packets_sent,
        "packets_recv": net.packets_recv,
    }

def get_uptime():
    """Повертає час роботи системи у зручному для читання форматі."""
    boot_time = datetime.fromtimestamp(psutil.boot_time())
    uptime_delta = datetime.now() - boot_time
    days = uptime_delta.days
    hours, remainder = divmod(uptime_delta.seconds, 3600)
    minutes, _ = divmod(remainder, 60)
    return f"{days}д {hours}г {minutes}хв"

def get_load_averages():
    """Повертає середні навантаження за 1, 5 та 15 хвилин."""
    load = os.getloadavg()
    return {"1хв": round(load[0], 2), "5хв": round(load[1], 2), "15хв": round(load[2], 2)}
```

### 5.2 Здоров'я VPN (`collectors/vpn_health.py`)

```python
import subprocess

def check_tailscale():
    """
    Перевіряє стан Tailscale.
    Повертає словник: running (bool), ip (str), peer_count (int), warnings (list)
    """
    result = {"running": False, "ip": "невідомо", "peer_count": 0, "warnings": []}
    try:
        output = subprocess.check_output(
            ["tailscale", "status"],
            stderr=subprocess.STDOUT,
            timeout=10,
            text=True
        )
        lines = output.strip().split("\n")
        if lines:
            parts = lines[0].split()
            if parts:
                result["ip"] = parts[0]
        result["peer_count"] = sum(1 for l in lines[1:] if l.strip())
        result["running"] = True

        if "Tailscale can't reach" in output:
            result["warnings"].append("DNS недоступний")
        if "offline" in output.lower():
            result["warnings"].append("Деякі вузли поза мережею")

    except subprocess.CalledProcessError as e:
        result["warnings"].append(f"помилка tailscale: {e.output}")
    except FileNotFoundError:
        result["warnings"].append("tailscale не встановлено")
    except subprocess.TimeoutExpired:
        result["warnings"].append("tailscale не відповів вчасно")
    return result

def check_openvpn():
    """
    Перевіряє стан служби OpenVPN у systemd.
    Повертає словник: running (bool), service_name (str)
    """
    result = {"running": False, "service_name": "невідомо"}
    try:
        output = subprocess.check_output(
            ["systemctl", "list-units", "--type=service", "--state=active", "--no-pager"],
            text=True, timeout=10
        )
        openvpn_services = [l for l in output.splitlines() if "openvpn" in l.lower()]
        if openvpn_services:
            result["running"] = True
            result["service_name"] = openvpn_services[0].split()[0]
        else:
            check = subprocess.run(
                ["systemctl", "is-active", "openvpn"],
                capture_output=True, text=True, timeout=10
            )
            result["running"] = check.stdout.strip() == "active"
            result["service_name"] = "openvpn"
    except Exception as e:
        result["service_name"] = f"перевірка не вдалася: {e}"
    return result
```

### 5.3 Мережевий трафік (`collectors/network_traffic.py`)

```python
import subprocess

def get_vnstat_summary():
    """
    Отримує зведення мережевого трафіку за 24 години за допомогою vnstat.
    Повертає відформатований рядок або повідомлення про помилку.
    """
    try:
        output = subprocess.check_output(
            ["vnstat", "--oneline"],
            text=True, timeout=10
        ).strip()
        parts = output.split(";")
        if len(parts) >= 6:
            return {
                "interface": parts[1],
                "rx_today": parts[3],
                "tx_today": parts[4],
                "total_today": parts[5],
            }
    except FileNotFoundError:
        return {"error": "vnstat не встановлено — виконайте: sudo apt install vnstat"}
    except subprocess.CalledProcessError:
        return {"error": "помилка vnstat — виконайте: sudo vnstat --create -i eth0"}
    except Exception as e:
        return {"error": str(e)}
    return {"error": "Не вдалося розібрати вивід vnstat"}
```

---

## Крок 6 — Написання головного скрипту звіту

### `notifiers/telegram.py`

```python
import requests
import os

def send_message(text):
    """Надсилає повідомлення до налаштованого чату Telegram."""
    token = os.environ.get("TELEGRAM_TOKEN")
    chat_id = os.environ.get("TELEGRAM_CHAT_ID")

    if not token or not chat_id:
        raise ValueError("TELEGRAM_TOKEN та TELEGRAM_CHAT_ID мають бути задані у .env")

    url = f"https://api.telegram.org/bot{token}/sendMessage"

    # Telegram має обмеження 4096 символів на повідомлення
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
Щогодинний звіт про стан сервера
Збирає системні метрики та надсилає їх у Telegram.
"""

import os
import sys
import logging
from dotenv import load_dotenv

load_dotenv("/opt/server-report/.env")

from collectors.system_metrics import (
    get_cpu, get_memory, get_disk,
    get_top_processes, get_network_io,
    get_uptime, get_load_averages
)
from collectors.vpn_health import check_tailscale, check_openvpn
from collectors.network_traffic import get_vnstat_summary
from notifiers.telegram import send_message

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
    """Повертає візуальний індикатор на основі відсотка."""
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
    """Збирає всі метрики та формує рядок звіту."""
    sections = []

    from datetime import datetime
    hostname = os.uname().nodename
    now = datetime.now().strftime("%Y-%m-%d %H:%M")
    sections.append(f"<b>📊 Звіт сервера: {hostname}</b>\n🕐 {now}")

    try:
        uptime = get_uptime()
        load = get_load_averages()
        sections.append(
            f"\n<b>⏱ Час роботи та навантаження</b>\n"
            f"Час роботи: {uptime}\n"
            f"Навантаження: {load['1хв']} / {load['5хв']} / {load['15хв']} (1/5/15 хв)"
        )
    except Exception as e:
        log.warning(f"Час роботи/навантаження: помилка: {e}")

    try:
        cpu = get_cpu()
        sections.append(f"\n<b>🖥 ЦП</b>\n{emoji_bar(cpu)}")
    except Exception as e:
        log.warning(f"Збір даних ЦП не вдався: {e}")

    try:
        mem = get_memory()
        sections.append(
            f"\n<b>💾 Пам'ять</b>\n"
            f"RAM:  {emoji_bar(mem['ram_percent'])}  ({mem['ram_used_gb']}ГБ / {mem['ram_total_gb']}ГБ)\n"
            f"Swap: {emoji_bar(mem['swap_percent'])}  ({mem['swap_used_gb']}ГБ / {mem['swap_total_gb']}ГБ)"
        )
    except Exception as e:
        log.warning(f"Збір даних пам'яті не вдався: {e}")

    try:
        disks = get_disk()
        disk_lines = "\n".join(
            f"{d['mount']}: {emoji_bar(d['percent'])}  ({d['used_gb']}ГБ / {d['total_gb']}ГБ)"
            for d in disks
        )
        sections.append(f"\n<b>💿 Диск</b>\n{disk_lines}")
    except Exception as e:
        log.warning(f"Збір даних диска не вдався: {e}")

    try:
        net = get_network_io()
        sections.append(
            f"\n<b>🌐 Мережевий I/O (з моменту завантаження)</b>\n"
            f"↑ Надіслано: {net['bytes_sent_gb']} ГБ ({net['packets_sent']:,} пакетів)\n"
            f"↓ Отримано: {net['bytes_recv_gb']} ГБ ({net['packets_recv']:,} пакетів)"
        )
    except Exception as e:
        log.warning(f"Мережевий I/O не вдався: {e}")

    try:
        traffic = get_vnstat_summary()
        if "error" in traffic:
            sections.append(f"\n<b>📈 Трафік за 24г</b>\n⚠️ {traffic['error']}")
        else:
            sections.append(
                f"\n<b>📈 Трафік за 24г ({traffic['interface']})</b>\n"
                f"↑ TX: {traffic['tx_today']}\n"
                f"↓ RX: {traffic['rx_today']}\n"
                f"Всього: {traffic['total_today']}"
            )
    except Exception as e:
        log.warning(f"vnstat не вдався: {e}")

    try:
        procs = get_top_processes(10)
        proc_lines = "\n".join(
            f"{i+1:2}. {p['name'][:20]:<20} ЦП: {p['cpu_percent']:5.1f}%  ПАМ: {p['memory_percent']:.1f}%"
            for i, p in enumerate(procs)
        )
        sections.append(f"\n<b>🔝 Топ 10 процесів</b>\n<pre>{proc_lines}</pre>")
    except Exception as e:
        log.warning(f"Список процесів не вдався: {e}")

    try:
        ts = check_tailscale()
        status = "✅ Працює" if ts["running"] else "🔴 Не працює"
        warn = " — ⚠️ " + ", ".join(ts["warnings"]) if ts["warnings"] else ""
        sections.append(
            f"\n<b>🔒 Tailscale VPN</b>\n"
            f"{status}{warn}\n"
            f"IP: {ts['ip']}  |  Вузли: {ts['peer_count']}"
        )
    except Exception as e:
        log.warning(f"Перевірка Tailscale не вдалася: {e}")

    try:
        vpn = check_openvpn()
        status = "✅ Працює" if vpn["running"] else "🔴 Не працює"
        sections.append(
            f"\n<b>🔐 OpenVPN</b>\n"
            f"{status} ({vpn['service_name']})"
        )
    except Exception as e:
        log.warning(f"Перевірка OpenVPN не вдалася: {e}")

    return "\n".join(sections)


def main():
    log.info("Починаємо збір даних для звіту про сервер...")
    try:
        report = build_report()
        send_message(report)
        log.info("Звіт успішно надіслано.")
    except Exception as e:
        log.error(f"Звіт не вдалося надіслати: {e}")
        sys.exit(1)


if __name__ == "__main__":
    main()
```

---

## Крок 7 — Ручне тестування

```bash
cd /opt/server-report
source venv/bin/activate
python main.py
```

Ви маєте побачити вивід логів і отримати повідомлення в Telegram.

**Якщо повідомлення надійшло:** ✅ Переходьте до Кроку 8.  
**Якщо є помилки:** Зверніться до розділу [Типові помилки та способи їх виправлення](#типові-помилки-та-способи-їх-виправлення).

---

## Крок 8 — Планування через Cron

Cron працює у мінімальному середовищі оболонки, де `source venv/bin/activate` не працює. Рішення — викликати Python venv **безпосередньо за його повним шляхом** — це має точно такий самий ефект, як активація venv, без жодного кроку активації.

```bash
# Відкрийте редактор crontab
crontab -e
```

Додайте цей рядок внизу:
```
0 * * * * cd /opt/server-report && venv/bin/python main.py >> /var/log/server-report.log 2>&1
```

`venv/bin/python` — це власний інтерпретатор venv — він вже знає про всі встановлені пакети. Для автоматизованих завдань активація не потрібна.

Це запускає скрипт на `0` хвилині кожної години (наприклад, 09:00, 10:00, 11:00...).

**Перевірте, що cron працює:**
```bash
# Перевірте службу cron
systemctl status cron

# Слідкуйте за логами в реальному часі
tail -f /var/log/server-report.log
```

---

## Крок 9 — Перевірка здоров'я Tailscale та OpenVPN

### Tailscale — Додаткові перевірки

```bash
# Ручна перевірка з командного рядка
tailscale status

# Пінг вузла для перевірки з'єднання
tailscale ping <ім'я-вузла>

# Перевірка роботи DNS через Tailscale
dig google.com @100.100.100.100
```

### OpenVPN — Керування службою

```bash
# Перевірте, які служби openvpn існують
systemctl list-units --type=service | grep openvpn

# Перевірте стан конкретної служби
systemctl status openvpn@назва-конфігу

# Перегляньте останні логи
journalctl -u openvpn@назва-конфігу -n 50

# Перезапустіть за потреби
sudo systemctl restart openvpn@назва-конфігу
```

---

## Крок 10 — Мережевий трафік за 24 години з vnstat

### Початкове налаштування

```bash
# Встановіть vnstat
sudo apt install vnstat

# Знайдіть назву основного мережевого інтерфейсу
ip link show

# Ініціалізуйте базу даних vnstat для вашого інтерфейсу (поширені назви: eth0, ens3, enp3s0)
sudo vnstat --create -i eth0

# Увімкніть та запустіть службу
sudo systemctl enable vnstat
sudo systemctl start vnstat
```

> **Примітка:** vnstat потребує часу для збору даних. Після ініціалізації зачекайте принаймні 1 годину, перш ніж дані про трафік стануть значущими.

### Корисні команди vnstat:

```bash
vnstat                    # Зведення для всіх інтерфейсів
vnstat -h                 # Погодинний трафік за останні 24 години
vnstat -d                 # Щоденні підсумки
vnstat --oneline          # Машинозчитувальний однорядковий формат (використовується у скрипті)
```

---

## Типові помилки та способи їх виправлення

### ❌ `ModuleNotFoundError: No module named 'psutil'`

**Причина:** psutil не встановлено, або встановлено для іншої версії Python.

**Виправлення:**
```bash
pip3 install psutil requests python-dotenv
# Якщо ви явно використовуєте python3:
python3 -m pip install psutil requests python-dotenv
```

---

### ❌ `ValueError: TELEGRAM_TOKEN must be set`

**Причина:** Файл `.env` не знайдено, або назва змінної неправильна.

**Виправлення:**
```bash
# Переконайтеся, що файл .env існує та має вміст
cat /opt/server-report/.env

# Переконайтеся, що навколо знаку = немає пробілів
# ПРАВИЛЬНО:   TELEGRAM_TOKEN=abc123
# НЕПРАВИЛЬНО: TELEGRAM_TOKEN = abc123

# Ручний тест
cd /opt/server-report
python3 -c "from dotenv import load_dotenv; import os; load_dotenv('.env'); print(os.environ.get('TELEGRAM_TOKEN'))"
```

---

### ❌ `requests.exceptions.HTTPError: 401 Unauthorized`

**Причина:** Токен Telegram неправильний або відкликаний.

**Виправлення:**
```bash
# Перевірте токен напряму
curl "https://api.telegram.org/botВАШ_ТОКЕН/getMe"
# Має повернути інформацію про вашого бота

# Якщо повертає {"ok":false,"error_code":401}: згенеруйте новий токен через @BotFather
```

---

### ❌ `requests.exceptions.HTTPError: 400 Bad Request — chat not found`

**Причина:** Chat ID неправильний, або ви ніколи не починали розмову з ботом.

**Виправлення:**
1. Відкрийте Telegram і надішліть `/start` своєму боту
2. Знову запустіть URL getUpdates для отримання правильного chat ID:
   ```
   https://api.telegram.org/botВАШ_ТОКЕН/getUpdates
   ```
3. Оновіть `TELEGRAM_CHAT_ID` у `.env`

---

### ❌ `FileNotFoundError: [Errno 2] No such file or directory: 'tailscale'`

**Причина:** Tailscale не встановлено.

**Виправлення:**
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

---

### ❌ `PermissionError: [Errno 13] Permission denied: '/var/log/server-report.log'`

**Причина:** Ваш користувач не має прав запису до `/var/log/`.

**Виправлення (Варіант А — використовуйте лог-файл у домашній директорії):**
```bash
# Змініть шлях до логу в main.py з:
logging.FileHandler("/var/log/server-report.log")
# На:
logging.FileHandler("/home/ВАШ_КОРИСТУВАЧ/server-report.log")
```

**Виправлення (Варіант Б — створіть лог-файл з правильними правами):**
```bash
sudo touch /var/log/server-report.log
sudo chown $USER:$USER /var/log/server-report.log
```

---

### ❌ Cron запускається, але повідомлення в Telegram не надходить

**Причина:** Cron працює у мінімальному середовищі — `source venv/bin/activate` не працює всередині cron, а `python3` може вказувати на системний Python, у якого не встановлено жодних пакетів.

**Виправлення:** Завжди використовуйте повний шлях до Python venv у crontab:
```bash
# Правильний запис у crontab
0 * * * * cd /opt/server-report && venv/bin/python main.py >> /home/ВАШ_КОРИСТУВАЧ/server-report.log 2>&1
```

Переконайтеся, що Python venv існує:
```bash
ls -la /opt/server-report/venv/bin/python
```

---

### ❌ `vnstat: Error: Not enough data available yet`

**Причина:** vnstat щойно ініціалізовано і ще не зібрало достатньо даних.

**Виправлення:** Зачекайте принаймні 5 хвилин після ініціалізації. Для перегляду за 24 години потрібно щонайменше 24 години даних. Скрипт обробляє це коректно і показуватиме попередження замість аварійного завершення.

---

### ❌ HTML-сутності відображаються як сирий текст у Telegram

**Причина:** Символ `&` в імені хоста або мітці не екранований.

**Виправлення:** У `main.py` замініть будь-який сирий символ `&` в рядках, що відображаються користувачеві, на `&amp;`. Скрипт вже робить це для "Час роботи &amp; навантаження" — дотримуйтесь того самого шаблону.

---

## Що ще варто моніторити

Коли базовий звіт запрацює, розгляньте можливість додати:

| Метрика | Як збирати | Чому важливо |
|---------|-----------|-------------|
| Невдалі служби systemd | `systemctl --failed --no-pager` | Виявляє тихі збої |
| Відкриті файлові дескриптори | `psutil.Process().open_files()` | Виявляє витоки ресурсів |
| Останні 5 входів SSH | `last -n 5` | Виявляє несанкціонований доступ |
| Очікувані оновлення безпеки | `apt list --upgradable 2>/dev/null \| grep security` | Підтримує систему захищеною |
| Термін дії SSL-сертифікату (дні) | `openssl s_client` + парсинг | Запобігає несподіваним збоям |
| Здоров'я Docker-контейнерів | `docker ps --format` | Виявляє нездорові контейнери |
| Температура ЦП | `psutil.sensors_temperatures()` | Критично для фізичних серверів |
| Час останнього резервного копіювання | Перевірте файл логу резервного копіювання | Підтверджує виконання резервних копій |
| Лічильники влучань брандмауера | `iptables -L -n -v` | Виявляє зондування та атаки |

---

## Найкращі практики безпеки

1. **Ніколи не вписуйте секрети напряму у код.** Завжди використовуйте `.env` або змінні середовища.
2. **Встановлюйте права доступу до файлів.** `chmod 600 .env` — лише ваш користувач має читати його.
3. **Регулярно змінюйте токени.** Відкликайте та перегенеруйте токен Telegram-бота кожні кілька місяців.
4. **Ніколи не комітьте `.env` до Git.** Переконайтеся, що `.gitignore` налаштовано перед `git init`.
5. **Ведіть локальні логи.** Завжди записуйте у лог-файл, щоб ви могли відлагодити невдалі звіти.
6. **Огортайте кожен збирач у try/except.** Одна зламана метрика не повинна руйнувати весь звіт.
7. **Запускайте скрипт від імені користувача без root-прав.** Лише окремі команди (наприклад, `iptables`) потребують sudo — використовуйте для них записи sudoers.

---

*Частина інфраструктурного інструментарію Glory-2-Ukraine.*  
*Репозиторій: https://github.com/Glory-2-Ukraine*

