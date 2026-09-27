Подробное руководство по созданию пользовательских сервисов systemd, структуре `.service` файлов и основным командам `systemctl`.

> **Примечание:** Все пользовательские и кастомные unit-файлы сервисов создаются в директории `/etc/systemd/system/`.

<img width="1245" height="657" alt="image" src="https://github.com/user-attachments/assets/8e30c9dc-8f6e-4dd4-9874-0862e7b76b2b" />

---

## 1. Секция [Unit] — Метаданные и порядок загрузки

Секция задаёт общее описание сервиса, а также правила и порядок его запуска относительно других служб.

| Параметр | Описание | Пример |
| :--- | :--- | :--- |
| **`Description`** | Человекочитаемое название и назначение сервиса | `Description=Production Web API Service` |
| **`Documentation`** | Ссылка на документацию (URL или man-страницу) | `Documentation=https://docs.example.com/api` |
| **`After`** | Запуск строго **после** указанных юнитов/сетей | `After=network.target remote-fs.target` |
| **`Wants`** | Мягкая зависимость (попытаться запустить указанный юнит, но не падать при его сбое) | `Wants=postgresql.service` |
| **`Requires`** | Жёсткая зависимость (если указанный юнит не запущен, данный сервис не стартует) | `Requires=docker.socket` |

---

## 2. Секция [Service] — Права, процессы и окружение

Секция описывает параметры выполнения процесса, пользователя, окружение, запуск и перезапуск.

### Права доступа и директории
* **`User`**: Пользователь ОС, от имени которого запускается процесс (`User=www-data` или `User=dos37` [130]).
* **`Group`**: Группа ОС для процесса (`Group=www-data`).
* **`WorkingDirectory`**: Рабочая директория приложения (`WorkingDirectory=/opt/application`).

### Команды запуска и остановки
* **`ExecStart`**: Абсолютный путь к исполняемому файлу и аргументам (`ExecStart=/usr/bin/python3 /opt/app/main.py` [153]).
* **`ExecStartPre` / `ExecStartPost`**: Команды, выполняемые до и после основного процесса.
* **`ExecReload`**: Команда для мягкой перезагрузки конфигурации без остановки процесса (`ExecReload=/bin/kill -HUP $MAINPID`).
* **`ExecStop`**: Команда для корректной остановки приложения.

### Окружение и переменные
* **`Environment`**: Переменные среды прямо в unit-файле (`Environment=NODE_ENV=production PORT=8080`).
* **`EnvironmentFile`**: Путь к файлу с переменными среды (`EnvironmentFile=/etc/default/myapp`).

### Политика перезапуска и типы
* **`Type`**: Тип процесса (`simple`, `oneshot`, `notify`, `forking`) [153].
* **`Restart`**: Условие автоперезапуска (`always`, `on-failure`) [125, 153].
* **`RestartSec`**: Задержка перед повторным запуском (`RestartSec=5s`).
* **`LimitNOFILE`**: Лимит открытых файловых дескрипторов (`LimitNOFILE=65536`).

---

## 3. Секция [Socket] — Активация по сетевому сокету (Socket Activation)

Systemd позволяет передавать сетевой сокет (порт или UNIX-сокет) сервису, чтобы сервис запускался автоматически при поступлении входящего сетевого соединения.

```ini
[Unit]
Description=Socket for Production Web API

[Socket]
ListenStream=8080
# или для слушания конкретного IP:
# ListenStream=127.0.0.1:8080
# или UNIX-сокета:
# ListenStream=/run/myapp.sock

[Install]
WantedBy=sockets.target
```

---

## 4. Секция [Install] — Управление автозагрузкой

Определяет таргет (целевое состояние системы), к которому привязывается сервис при выполнении команды `systemctl enable` [153].

| Параметр | Описание | Пример |
| :--- | :--- | :--- |
| **`WantedBy`** | Таргет автозапуска (обычно многопользовательский режим) | `WantedBy=multi-user.target` [130, 153] |
| **`Alias`** | Дополнительный псевдоним службы | `Alias=myapp.service` |

---

## 5. Полный пример production-юнита (`/etc/systemd/system/myapp.service`)

```ini
[Unit]
Description=Production Web Application Service
After=network.target postgresql.service
Wants=postgresql.service

[Service]
Type=simple
User=dos37
Group=dos37
WorkingDirectory=/opt/application
Environment=PORT=8080 PYTHONUNBUFFERED=1
EnvironmentFile=/etc/default/myapp

ExecStart=/usr/bin/python3 /opt/application/app.py
ExecReload=/bin/kill -HUP $MAINPID

Restart=always
RestartSec=5s
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
```

---

## 6. Порядок применения изменений и отладка

1. Перечитать файлы конфигурации с диска в оперативную память:
   ```bash
   sudo systemctl daemon-reload
   ```
2. Включить автозапуск и запустить сервис в один шаг:
   ```bash
   sudo systemctl enable --now myapp.service
   ```
3. Проверить статус и просмотреть журналы:
   ```bash
   sudo systemctl status myapp.service
   sudo journalctl -u myapp.service -f --since "10 min ago"
   ```