Подробное руководство по созданию пользовательских сервисов systemd, структуре `.service` файлов и основным командам `systemctl`.

> **Примечание:** Все пользовательские и кастомные unit-файлы сервисов создаются в директории `/etc/systemd/system/`.

<img width="1245" height="657" alt="image" src="https://github.com/user-attachments/assets/8e30c9dc-8f6e-4dd4-9874-0862e7b76b2b" />

---

## 1. Структура Unit-файла (.service)

Unit-файл состоит из трех основных секций: `[Unit]`, `[Service]` и `[Install]`.

```ini
[Unit]
Description=My Custom Application Service

[Service]
Type=simple
ExecStart=/usr/bin/python3 /opt/application/app.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Разбор основных секций и параметров:

| Секция | Параметр | Описание |
| :--- | :--- | :--- |
| **`[Unit]`** | `Description` | Описание назначения и функции сервиса. |
| **`[Service]`** | `Type` | Тип запуска: `simple` (стандартный процесс) или `oneshot` (однократное выполнение задачи/скрипта). |
| | `ExecStart` | Полный абсолютный путь к исполняемому файлу или команде с аргументами. |
| | `Restart` | Условие автоперезапуска процесса (например, `always` или `on-failure`). |
| **`[Install]`** | `WantedBy` | Таргет (уровень запуска), при котором сервис будет автоматически включаться. Обычно `multi-user.target`. |

---

## 2. Основные команды управления `systemctl`

После добавления или изменения unit-файла в `/etc/systemd/system/` необходимо перечитать конфигурацию и применить изменения.

> **Важно:** Всегда выполняйте `daemon-reload` после любого редактирования unit-файла!

```bash
sudo systemctl daemon-reload
```

### Команды управления сервисами:

| Команда | Назначение |
| :--- | :--- |
| `sudo systemctl status <service>` | Проверить текущий статус работы и последние логи сервиса. |
| `sudo systemctl start <service>` | Запустить сервис. |
| `sudo systemctl stop <service>` | Остановить работающий сервис. |
| `sudo systemctl restart <service>` | Перезапустить сервис. |
| `sudo systemctl enable <service>` | Включить автозапуск сервиса при загрузке системы. |
| `sudo systemctl disable <service>` | Отключить автозапуск сервиса. |

> **Совет:** Команда для одновременного включения автозапуска и немедленного старта сервиса:
> ```bash
> sudo systemctl enable --now <service>
> ```

---

## 3. Мониторинг и диагностика

Для просмотра списка активных таймеров и логов работы используйте команды:

```bash
# Просмотр списка всех активных таймеров systemd
sudo systemctl list-timers

# Просмотр логов конкретного сервиса через journalctl
sudo journalctl -u <service> -f
```

---

## 4. Чек-лист по созданию нового сервиса

- [ ] Создать исполняемый файл или скрипт приложения.
- [ ] Создать файл `/etc/systemd/system/my-service.service`.
- [ ] Заполнить секции `[Unit]`, `[Service]` и `[Install]`.
- [ ] Применить изменения командой `sudo systemctl daemon-reload`.
- [ ] Запустить сервис и проверить статус (`sudo systemctl start my-service`).
- [ ] Включить автозапуск (`sudo systemctl enable my-service`).
