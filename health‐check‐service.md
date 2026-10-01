# Health-check для сервиса: три проверки, которые ловят всё

**Как написать bash-скрипт, который отличит «сервис работает» от «порт занят чужим процессом» и вернёт корректный exit code для cron, CI или systemd timer.**

---

## Содержание

- [Зачем нужен health-check](#зачем-нужен-health-check)
- [Три уровня проверки](#три-уровня-проверки)
- [Полный скрипт](#полный-скрипт)
- [Разбор приёмов](#разбор-приёмов)
- [Как читать вывод](#как-читать-вывод)
- [Использование в cron и systemd](#использование-в-cron-и-systemd)
- [Что можно расширить](#что-можно-расширить)
- [Чек-лист](#чек-лист)
- [См. также](#см-также)

---

## Зачем нужен health-check

Когда сервис запущен как systemd-демон, недостаточно проверить, что «юнит активен». Возможны ситуации:

| Симптом | Что происходит |
|---|---|
| Демон `active`, но порт не слушается | Процесс упал после старта |
| Порт слушается, но отвечает `500` | Баг в приложении |
| Порт слушается **чужим** процессом | Наш сервис не запустился, а порт занят кем-то другим |
| Порт слушается, но `/health` не отвечает | Приложение зависло |

Ни одна из этих ситуаций не видна, если проверять только `systemctl is-active`. **Health-check должен проверять три уровня независимо.**

---

## Три уровня проверки

| # | Уровень | Инструмент | Что ловит |
|---|---|---|---|
| 1 | Статус демона | `systemctl is-active` + `SubState` | Упавший / не запущенный юнит |
| 2 | TCP-порт | `ss` / `netstat` / `/dev/tcp` | Порт закрыт или занят |
| 3 | HTTP-эндпоинт | `curl` / `wget` | Приложение не отвечает или отвечает неверно |

Скрипт возвращает **exit code 0**, если всё хорошо, и **1**, если есть проблемы — это позволяет использовать его в cron, CI или systemd timer.

---

## Полный скрипт

Файл `check_http_server.sh`:

```bash
#!/usr/bin/env bash
#
# check_http_server.sh — проверка работоспособности http_server.service
#
# Проверяет:
#   1. Статус systemd-демона (active/running)
#   2. Доступность TCP-порта приложения (8080)
#   3. Ответ эндпоинта /health (HTTP 200 + "status":"ok")
#
# Exit code: 0 — всё ок, 1 — есть проблемы.

set -u

SERVICE="http_server.service"
HOST="127.0.0.1"
PORT="8080"
HEALTH_URL="http://${HOST}:${PORT}/health"

fail=0
ok()   { echo "[OK]   $*"; }
err()  { echo "[FAIL] $*"; fail=1; }
info() { echo "[INFO] $*"; }

# --- 1. Статус демона ------------------------------------------------------
echo "== 1. Проверка статуса демона ${SERVICE} =="

if ! systemctl list-unit-files --type=service 2>/dev/null | grep -q "^${SERVICE}"; then
    err "Unit ${SERVICE} не найден"
else
    state=$(systemctl is-active "${SERVICE}" 2>/dev/null || true)
    sub=$(systemctl show -p SubState --value "${SERVICE}" 2>/dev/null || true)

    if [[ "${state}" == "active" && "${sub}" == "running" ]]; then
        ok "Демон активен (state=${state}, sub=${sub})"
    else
        err "Демон не запущен (state=${state:-unknown}, sub=${sub:-unknown})"
        info "Подсказка: journalctl -u ${SERVICE} -n 50 --no-pager"
    fi
fi

# --- 2. Доступность порта --------------------------------------------------
echo
echo "== 2. Проверка доступности порта ${HOST}:${PORT} =="

port_open=0

if command -v ss >/dev/null 2>&1; then
    ss -ltnH 2>/dev/null | awk '{print $4}' | grep -qE "[:.]${PORT}$" && port_open=1
elif command -v netstat >/dev/null 2>&1; then
    netstat -ltn 2>/dev/null | awk '{print $4}' | grep -qE "[:.]${PORT}$" && port_open=1
fi

if [[ ${port_open} -eq 0 ]]; then
    if (exec 3<>"/dev/tcp/${HOST}/${PORT}") 2>/dev/null; then
        exec 3>&- 3<&-
        port_open=1
        info "Порт не виден в ss/netstat, но TCP-соединение устанавливается"
    fi
fi

if [[ ${port_open} -eq 1 ]]; then
    ok "Порт ${PORT} слушается и доступен"
else
    err "Порт ${PORT} недоступен"
fi

# --- 3. Эндпоинт /health ---------------------------------------------------
echo
echo "== 3. Проверка эндпоинта ${HEALTH_URL} =="

http_code="000"
body=""

if command -v curl >/dev/null 2>&1; then
    tmp=$(mktemp)
    http_code=$(curl -s -o "${tmp}" -w "%{http_code}" --max-time 5 "${HEALTH_URL}" || echo "000")
    body=$(cat "${tmp}" 2>/dev/null || true)
    rm -f "${tmp}"
elif command -v wget >/dev/null 2>&1; then
    tmp=$(mktemp)
    http_code=$(wget -q -O "${tmp}" --server-response --timeout=5 "${HEALTH_URL}" 2>&1 \
                | awk '/HTTP\// {code=$2} END {print code}')
    body=$(cat "${tmp}" 2>/dev/null || true)
    rm -f "${tmp}"
else
    err "Не найден ни curl, ни wget"
fi

[[ "${http_code}" == "200" ]] && ok "HTTP-код 200" || err "Неожиданный HTTP-код: ${http_code}"

if [[ -n "${body}" ]] && echo "${body}" | grep -q '"status"[[:space:]]*:[[:space:]]*"ok"'; then
    ok "Тело содержит \"status\": \"ok\" — ${body}"
elif echo "${body}" | grep -qw "ok"; then
    ok "Тело содержит \"ok\" — ${body}"
else
    err "В ответе нет \"ok\": ${body:-<пусто>}"
fi

# --- Итог ------------------------------------------------------------------
echo
if [[ ${fail} -eq 0 ]]; then
    echo "Все проверки пройдены успешно."
    exit 0
else
    echo "Обнаружены проблемы — см. вывод выше."
    exit 1
fi
```

Установка и запуск:

```bash
chmod +x check_http_server.sh
./check_http_server.sh
echo "exit=$?"
```

---

## Разбор приёмов

### `set -u` — защита от опечаток

Заставляет bash падать при обращении к **необъявленной переменной**:

```bash
set -u
echo "${NONEXISTENT}"    # → bash: NONEXISTENT: unbound variable
```

Формы `${VAR:-default}` **безопасны** — они не падают:

```bash
echo "${state:-unknown}" # → unknown, если state не задана
```

Почему не `set -e`: скрипт **намеренно** запускает команды, которые могут провалиться (`systemctl is-active`, `curl`, `grep`), и сам обрабатывает их код возврата. С `-e` он умрёт на первой же неудаче, не дойдя до `[FAIL]`.

### Функции `ok` / `err` / `info` и накопитель `fail`

```bash
fail=0
ok()   { echo "[OK]   $*"; }
err()  { echo "[FAIL] $*"; fail=1; }
info() { echo "[INFO] $*"; }
```

- `$*` — все аргументы функции, склеенные пробелом.
- `err` попутно ставит `fail=1` — накопитель проблем.
- В конце скрипта **один** `exit` на основе `fail`.

Такой паттерн позволяет **пройти все проверки** и показать полную картину, а не упасть на первой же. Это критично для диагностики: если демон упал и порт закрыт, вы увидите **обе** проблемы за один запуск.

### Многоуровневый fallback

- **Порт:** `ss` → `netstat` → `/dev/tcp`
- **HTTP:** `curl` → `wget`

Так скрипт работает на минимальных системах, где нет `ss` или `curl`.

### Группировка `( ... )` для файловых дескрипторов

```bash
if (exec 3<>"/dev/tcp/${HOST}/${PORT}") 2>/dev/null; then
    exec 3>&- 3<&-
    ...
fi
```

Круглые скобки создают **subshell** — `fd 3` открывается только внутри и автоматически закрывается при выходе. Квадратные `{ ...; }` оставили бы дескриптор открытым в текущем shell.

### Проверка JSON без `jq`

```bash
grep -q '"status"[[:space:]]*:[[:space:]]*"ok"'
```

`[[:space:]]*` допускает любое количество пробелов между `:` и значением — это покрывает и `{"status":"ok"}`, и `{"status": "ok"}`. Если `jq` доступен и хочется строгости — можно так:

```bash
echo "${body}" | jq -e '.status == "ok"' >/dev/null
```

Но для простой проверки `grep` достаточно и не тянет зависимость.

---

## Как читать вывод

### Успех

```text
== 1. Проверка статуса демона http_server.service ==
[OK]   Демон активен (state=active, sub=running)

== 2. Проверка доступности порта 127.0.0.1:8080 ==
[OK]   Порт 8080 слушается и доступен

== 3. Проверка эндпоинта http://127.0.0.1:8080/health ==
[OK]   HTTP-код 200
[OK]   Тело содержит "status": "ok" — {"status": "ok", "endpoint": "health"}

Все проверки пройдены успешно.
```

### Сервис лежит, порт занят чужим процессом

```text
== 1. Проверка статуса демона http_server.service ==
[FAIL] Демон не запущен (state=inactive, sub=dead)
[INFO] Подсказка: journalctl -u http_server.service -n 50 --no-pager

== 2. Проверка доступности порта 127.0.0.1:8080 ==
[OK]   Порт 8080 слушается и доступен

== 3. Проверка эндпоинта http://127.0.0.1:8080/health ==
[FAIL] Неожиданный HTTP-код: 000
[FAIL] В ответе нет "ok": <пусто>

Обнаружены проблемы — см. вывод выше.
```

Видно сразу: демон лежит, а порт держит кто-то другой. Именно для этого и нужны три независимые проверки.

---

## Использование в cron и systemd

### Cron — каждые 5 минут

```bash
crontab -e
```

Добавить:

```cron
*/5 * * * * /opt/http_server/check_http_server.sh >> /var/log/http_check.log 2>&1
```

### Systemd timer

Файл `/etc/systemd/system/check-http-server.service`:

```ini
[Unit]
Description=Check http_server health

[Service]
Type=oneshot
ExecStart=/opt/http_server/check_http_server.sh
User=web-user
```

Файл `/etc/systemd/system/check-http-server.timer`:

```ini
[Unit]
Description=Run http_server check every 5 min

[Timer]
OnBootSec=1min
OnUnitActiveSec=5min
Unit=check-http-server.service

[Install]
WantedBy=timers.target
```

Активация:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now check-http-server.timer
systemctl list-timers check-http-server.timer
```

Логи проверок:

```bash
journalctl -u check-http-server.service -n 50
```

### Получение уведомлений

Простейший вариант — добавить в конец скрипта отправку в Telegram при `fail=1`:

```bash
if [[ ${fail} -ne 0 ]]; then
    curl -s -X POST "https://api.telegram.org/bot${TG_TOKEN}/sendMessage" \
        -d chat_id="${TG_CHAT_ID}" \
        -d text="http_server health-check failed on $(hostname)" >/dev/null
fi
```

Токен и chat_id — через переменные окружения в unit-файле, не в коде.

---

## Что можно расширить

- **Проверка latency**: замерять время ответа `/health` и алертить, если больше N мс.
- **Проверка нескольких эндпоинтов**: `/`, `/health`, `/time` в цикле.
- **Проверка TLS**: `curl --cacert ...` для HTTPS.
- **Метрики для Prometheus**: отдавать `http_check_status{service="..."} 0|1` через textfile collector.
- **Логи в JSON**: для парсинга в ELK / Loki.

---

## Чек-лист

- [ ] Скрипт начинается с `#!/usr/bin/env bash` и `set -u`
- [ ] Три проверки: демон, порт, эндпоинт
- [ ] Каждая проверка независима — падение одной не мешает другим
- [ ] Fallback: `ss`/`netstat`/`/dev/tcp` для порта, `curl`/`wget` для HTTP
- [ ] Возврат корректного `exit code` (0 — ок, 1 — проблемы)
- [ ] Понятный формат вывода: `[OK]`, `[FAIL]`, `[INFO]`
- [ ] Есть подсказка (`journalctl -u ...`), если демон упал
- [ ] Скрипт протестирован в трёх сценариях: всё ок, сервис лежит, порт занят
- [ ] Настроен запуск по расписанию (cron или systemd timer)
- [ ] При падении — уведомление (опционально)

---

## См. также

- [Systemd для Python: от скрипта до демона](systemd-python-service) — что именно проверяем
- [Практический гид по Bash](Практический-гид-по-Bash) — синтаксис, переменные, пайпы, условия
- [Шпаргалка по systemd](Шпаргалка-по-systemd-Unit-файлы) — `systemctl`, unit-файлы