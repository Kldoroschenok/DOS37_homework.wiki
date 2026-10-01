# Systemd для Python: от скрипта до production-демона

**Как превратить обычный Python-скрипт в полноценный systemd-сервис, работающий от отдельного пользователя, с автоперезапуском и логами в journald.**

---

## Содержание

- [Введение](#введение)
- [Что понадобится](#что-понадобится)
- [Шаг 1. Создаём системного пользователя](#шаг-1-создаём-системного-пользователя)
- [Шаг 2. Кладём приложение в /opt](#шаг-2-кладём-приложение-в-opt)
- [Шаг 3. Пишем unit-файл](#шаг-3-пишем-unit-файл)
- [Шаг 4. Активируем сервис](#шаг-4-активируем-сервис)
- [Разбор директив unit-файла](#разбор-директив-unit-файла)
- [Типичные проблемы и их решения](#типичные-проблемы-и-их-решения)
- [Полезные команды](#полезные-команды)
- [Чек-лист](#чек-лист)
- [См. также](#см-также)

---

## Введение

`systemd` — стандартный менеджер служб в современных Linux-дистрибутивах. Он позволяет запускать приложение как **демон** — в фоне, автоматически, с перезапуском при падении и стартом при загрузке системы.

В этой статье — практический кейс: превращаем Python-скрипт `http_server.py` (простой HTTP-сервер на стандартной библиотеке) в сервис `http_server.service`, работающий от непривилегированного пользователя `web-user`.

Теоретическая база по unit-файлам и `systemctl` — в [Шпаргалке по systemd](Шпаргалка-по-systemd-Unit-файлы).

---

## Что понадобится

- Linux с systemd (Ubuntu 20.04+, Debian 11+, Fedora и т.п.)
- Python 3.8+
- Права `sudo`
- Тестовый скрипт `http_server.py` — минимальный HTTP-сервер, слушающий порт 8080

---

## Шаг 1. Создаём системного пользователя

Запускать сетевые сервисы от `root` — плохая практика. Заведём отдельного пользователя **без права логина** и **без домашней директории**:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin web-user
```

| Флаг | Значение |
|---|---|
| `--system` | Системный пользователь (UID < 1000) |
| `--no-create-home` | Не создавать `/home/web-user` |
| `--shell /usr/sbin/nologin` | Запретить интерактивный логин |

Проверка:

```bash
id web-user
# → uid=995(web-user) gid=995(web-user) groups=995(web-user)
```

---

## Шаг 2. Кладём приложение в /opt

`/opt` — стандартное место для «дополнительного» ПО, не входящего в дистрибутив.

```bash
sudo mkdir -p /opt/http_server
sudo cp http_server.py /opt/http_server/
sudo chown -R web-user:web-user /opt/http_server
sudo chmod 755 /opt/http_server
sudo chmod 644 /opt/http_server/http_server.py
```

Проверка прав:

```bash
ls -la /opt/http_server
# → drwxr-xr-x  web-user web-user  .
#   -rw-r--r--  web-user web-user  http_server.py
```

---

## Шаг 3. Пишем unit-файл

Создаём `/etc/systemd/system/http_server.service`:

```ini
[Unit]
Description=Custom HTTP Server App
After=network.target

[Service]
Type=simple
User=web-user
Group=web-user
WorkingDirectory=/opt/http_server
ExecStart=/usr/bin/python3 /opt/http_server/http_server.py
Restart=on-failure
RestartSec=3
StandardOutput=journal
StandardError=journal

# Ограничения безопасности
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full
ProtectHome=true

[Install]
WantedBy=multi-user.target
```

> **Совет:** не копируйте слепо — читайте разбор директив ниже, чтобы понимать, что именно делает каждая строка.

---

## Шаг 4. Активируем сервис

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now http_server.service
sudo systemctl status http_server.service
```

Ожидаемый результат:

```text
● http_server.service - Custom HTTP Server App
     Loaded: loaded (/etc/systemd/system/http_server.service; enabled)
     Active: active (running) since ...
   Main PID: 12345 (python3)
```

Проверка работы приложения:

```bash
curl http://127.0.0.1:8080/health
# → {"status": "ok", "endpoint": "health"}
```

---

## Разбор директив unit-файла

### Секция `[Unit]`

| Директива | Что делает |
|---|---|
| `Description` | Человекочитаемое имя сервиса |
| `After=network.target` | Запускать **после** готовности сети |

### Секция `[Service]`

| Директива | Что делает |
|---|---|
| `Type=simple` | Основной процесс не форкается (типично для Python) |
| `User` / `Group` | Под каким пользователем работать |
| `WorkingDirectory` | Рабочая директория процесса |
| `ExecStart` | Команда запуска |
| `Restart=on-failure` | Перезапускать при падении |
| `RestartSec=3` | Пауза между попытками (в секундах) |
| `StandardOutput=journal` | stdout → journald |
| `StandardError=journal` | stderr → journald |

### Директивы безопасности

| Директива | Что делает |
|---|---|
| `NoNewPrivileges=true` | Запретить процессу получать новые привилегии (например, через setuid) |
| `PrivateTmp=true` | Изолированный `/tmp` для сервиса |
| `ProtectSystem=full` | `/usr`, `/boot`, `/etc` — только для чтения |
| `ProtectHome=true` | `/home`, `/root`, `/run/user` недоступны |

### Секция `[Install]`

| Директива | Что делает |
|---|---|
| `WantedBy=multi-user.target` | Включить сервис в обычный режим загрузки |

### Про привилегированные порты

Если сервису нужен порт `< 1024` (например, 80), `web-user` не сможет его слушать без дополнительных прав. Добавьте в `[Service]`:

```ini
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
```

Тогда пользователь получит **ровно одну** capability — привязку к привилегированному порту, и ничего больше.

---

## Типичные проблемы и их решения

### 1. `Failed to enable unit: Unit file ... does not exist`

Причина: имя файла и имя, которое вы передаёте в `systemctl`, **не совпадают** посимвольно. `http_server.service` и `http-server.service` — это **разные** юниты.

Проверьте:

```bash
ls -la /etc/systemd/system | grep http
```

И вызывайте то имя, которое видите на диске. После переименования — не забудьте `sudo systemctl daemon-reload`.

### 2. `Address already in use`

Порт 8080 занят другим процессом (например, вы ранее запускали скрипт вручную).

```bash
# Кто держит порт
sudo ss -ltnp | grep :8080

# Убить
sudo fuser -k -n tcp 8080

# Перезапустить сервис
sudo systemctl reset-failed http_server.service
sudo systemctl start http_server.service
```

> `reset-failed` обязателен: systemd запоминает частые падения (`start request repeated too quickly`) и отказывается запускать юнит снова.

### 3. `Failed with result 'exit-code'`

Смотрим точную причину:

```bash
journalctl -u http_server.service -n 80 --no-pager
```

Там будет Python-traceback или системное сообщение об ошибке.

### 4. `Permission denied` при чтении файла

Проверьте, что `web-user` может читать скрипт:

```bash
sudo -u web-user cat /opt/http_server/http_server.py | head
```

Если нет — вернитесь к шагу 2.

---

## Полезные команды

### Управление

```bash
sudo systemctl start   http_server.service
sudo systemctl stop    http_server.service
sudo systemctl restart http_server.service
sudo systemctl reload  http_server.service
```

### Состояние

```bash
systemctl status     http_server.service
systemctl is-active  http_server.service
systemctl is-enabled http_server.service
systemctl list-units --type=service | grep http
```

### Логи

```bash
journalctl -u http_server.service -f              # в реальном времени
journalctl -u http_server.service --since "1 hour ago"
journalctl -u http_server.service -n 100 --no-pager
journalctl -u http_server.service -p err           # только ошибки
```

### Изменение unit-файла

```bash
sudo nano /etc/systemd/system/http_server.service
sudo systemctl daemon-reload
sudo systemctl restart http_server.service
```

### Изменение в самом скрипте

```bash
sudo systemctl restart http_server.service
# daemon-reload НЕ нужен — изменился код, а не unit
```

---

## Чек-лист

- [ ] Системный пользователь `web-user` создан
- [ ] Приложение лежит в `/opt/http_server/`
- [ ] Владелец файлов — `web-user:web-user`
- [ ] Unit-файл `/etc/systemd/system/http_server.service` создан
- [ ] Имя файла и имя в `systemctl` совпадают **посимвольно**
- [ ] `sudo systemctl daemon-reload` выполнен
- [ ] Сервис активен: `systemctl is-active http_server.service` → `active`
- [ ] Порт слушается: `ss -ltnp | grep :8080`
- [ ] Приложение отвечает: `curl http://127.0.0.1:8080/health`
- [ ] Логи пишутся: `journalctl -u http_server.service -n 20`
- [ ] Сервис включён в автозапуск: `systemctl is-enabled http_server.service` → `enabled`
- [ ] Перезагрузка системы не ломает сервис

---

## См. также

- [Шпаргалка по systemd](Шпаргалка-по-systemd-Unit-файлы) — теория юнитов, типы, `systemctl`
- [Health-check для сервиса](health-check-service) — как автоматически проверять, что сервис жив
- [Практический гид по Bash](Практический-гид-по-Bash) — написание скриптов, `set -u`, `exit code`