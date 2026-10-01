# SSH для GitHub: подключение без пароля и токенов

**Как настроить SSH-ключ, чтобы `git push` и `git pull` работали без ввода пароля, и как диагностировать типичные ошибки аутентификации.**

---

## Содержание

- [Зачем SSH, а не HTTPS](#зачем-ssh-а-не-https)
- [Шаг 1. Проверяем существующие ключи](#шаг-1-проверяем-существующие-ключи)
- [Шаг 2. Генерируем ключ](#шаг-2-генерируем-ключ)
- [Шаг 3. Добавляем ключ в SSH-агент](#шаг-3-добавляем-ключ-в-ssh-агент)
- [Шаг 4. Копируем публичный ключ](#шаг-4-копируем-публичный-ключ)
- [Шаг 5. Добавляем ключ на GitHub](#шаг-5-добавляем-ключ-на-github)
- [Шаг 6. Проверяем подключение](#шаг-6-проверяем-подключение)
- [Шаг 7. Использование в git](#шаг-7-использование-в-git)
- [Типичные проблемы](#типичные-проблемы)
- [Диагностика: какой ключ используется](#диагностика-какой-ключ-используется)
- [Чек-лист](#чек-лист)
- [См. также](#см-также)

---

## Зачем SSH, а не HTTPS

| Критерий | HTTPS | SSH |
|---|---|---|
| Пароль при каждом push | Токен / PAT | Не нужен |
| Срок действия | Токен истекает | Ключ бессрочный |
| Автоматизация (CI, скрипты) | Неудобно | Идеально |
| Настройка | Разовая, но с токеном | Разовая, но с ключом |

SSH — **стандарт** для работы с GitHub с Linux-машины.

---

## Шаг 1. Проверяем существующие ключи

```bash
ls -la ~/.ssh
```

Ожидаемые файлы, если ключ уже есть:

```text
id_ed25519
id_ed25519.pub     ← публичный, его и добавляем на GitHub
```

Если видите `id_ed25519.pub` — можно пропустить шаг 2.

---

## Шаг 2. Генерируем ключ

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

- Нажмите **Enter**, чтобы сохранить в `~/.ssh/id_ed25519`.
- Парольная фраза (passphrase) — **рекомендуется**, но не обязательна. Если не хотите — просто нажмите Enter дважды.

Проверка:

```bash
ls -la ~/.ssh/id_ed25519*
# → id_ed25519      (приватный, никому не отдавать)
#   id_ed25519.pub  (публичный, для GitHub)
```

> **Почему `ed25519`, а не RSA?** Короче, быстрее, современнее. Если нужна совместимость со старыми системами: `ssh-keygen -t rsa -b 4096 -C "..."`.

---

## Шаг 3. Добавляем ключ в SSH-агент

Агент хранит ключи в памяти на время сессии — не придётся вводить парольную фразу при каждом использовании.

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Проверка:

```bash
ssh-add -l
# → 256 SHA256:... your_email@example.com (ED25519)
```

### Автозапуск агента при логине

Добавьте в `~/.bashrc`:

```bash
if [ -z "$SSH_AUTH_SOCK" ]; then
    eval "$(ssh-agent -s)" >/dev/null
    ssh-add ~/.ssh/id_ed25519 2>/dev/null
fi
```

Теперь после каждого логина ключ уже подхвачен.

---

## Шаг 4. Копируем публичный ключ

```bash
cat ~/.ssh/id_ed25519.pub
```

Вывод — одна строка:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... your_email@example.com
```

Скопируйте её **целиком**, включая `ssh-ed25519` в начале и email в конце.

---

## Шаг 5. Добавляем ключ на GitHub

1. Откройте https://github.com/settings/keys
2. **New SSH key**
3. **Title**: понятное имя (например, `Linux laptop`)
4. **Key type**: `Authentication Key`
5. **Key**: вставьте скопированную строку
6. **Add SSH key**

---

## Шаг 6. Проверяем подключение

```bash
ssh -T git@github.com
```

При первом подключении:

```text
The authenticity of host 'github.com (...)' can't be established.
Are you sure you want to continue connecting (yes/no)?
```

Напишите `yes`. Затем:

```text
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

**Обратите внимание на формат ответа — это важно:**

| Ответ | Значение |
|---|---|
| `Hi username!` | Ключ **аккаунта** — полный доступ ко всем вашим репозиториям |
| `Hi username/repo!` | **Deploy key** — привязан к одному репозиторию, по умолчанию **read-only** |

Если увидели второе и хотите пушить — либо добавьте тот же ключ в https://github.com/settings/keys, либо включите **Allow write access** в настройках deploy key.

---

## Шаг 7. Использование в git

### Клонирование

```bash
git clone git@github.com:username/repo.git
```

### Переключение существующего репозитория с HTTPS на SSH

```bash
git remote set-url origin git@github.com:username/repo.git
git remote -v
```

Ожидаемый вывод:

```text
origin  git@github.com:username/repo.git (fetch)
origin  git@github.com:username/repo.git (push)
```

### Первый push новой ветки

```bash
git push --set-upstream origin branch-name
```

После этого достаточно `git push` без аргументов.

Чтобы это происходило **автоматически**:

```bash
git config --global push.autoSetupRemote true
```

Теперь **первый** `git push` новой ветки сам создаст upstream.

---

## Типичные проблемы

### `Permission denied (publickey)`

Ключ не подходит. Проверьте:

```bash
ssh -vT git@github.com 2>&1 | grep -i 'Offering\|identity file'
```

Убедитесь, что отпечаток ключа, которым идёт подключение, есть в настройках GitHub:

```bash
ssh-keygen -lf ~/.ssh/id_ed25519.pub
```

Сравните вывод с отпечатками в https://github.com/settings/keys.

### `The key ... has been marked as read only`

Ключ используется как **Deploy key** без галочки write access. Решения:

- добавить тот же ключ как **SSH key аккаунта** на https://github.com/settings/keys,
- либо включить **Allow write access** в настройках Deploy key,
- либо перейти на HTTPS + Personal Access Token.

### `Repository moved`

```text
remote: This repository moved. Please use the new location:
remote:   git@github.com:NewName/repo.git
```

GitHub поменял канонический URL (например, регистр имени владельца). Обновите:

```bash
git remote set-url origin git@github.com:NewName/repo.git
```

### `~/.ssh/config` подменяет ключ

Если в `~/.ssh/config` есть:

```text
Host github.com
    IdentityFile ~/.ssh/some_other_key
    IdentitiesOnly yes
```

то git идёт **не тем** ключом. Уберите `IdentitiesOnly yes` или укажите правильный файл.

---

## Диагностика: какой ключ используется

### Проверить все ключи и их отпечатки

```bash
for k in ~/.ssh/*.pub; do echo "== $k"; ssh-keygen -lf "$k"; done
```

### Проверить, какой ключ видит SSH-агент

```bash
ssh-add -l
```

### Проверить, какой ключ реально предлагается GitHub

```bash
ssh -vT git@github.com 2>&1 | grep -i 'Offering\|identity file\|Authenticated'
```

Ожидаемый вывод:

```text
debug1: Offering public key: /home/user/.ssh/id_ed25519 ED25519 SHA256:...
debug1: Authentications that can continue: publickey
debug1: Server accepts key: /home/user/.ssh/id_ed25519 ED25519 SHA256:...
```

### Проверить, какой ключ выберет ssh для github.com

```bash
ssh -G github.com | grep -i identityfile
```

### Проверить, нет ли подмены в config

```bash
cat ~/.ssh/config 2>/dev/null
```

---

## Чек-лист

- [ ] Ключ `~/.ssh/id_ed25519` сгенерирован (или уже был)
- [ ] Публичный ключ добавлен на https://github.com/settings/keys
- [ ] `ssh -T git@github.com` отвечает `Hi username!` (не `username/repo!`)
- [ ] Ключ добавлен в ssh-agent: `ssh-add -l` показывает его
- [ ] `git remote -v` показывает SSH-URL (`git@github.com:...`)
- [ ] `git push` работает без запроса пароля
- [ ] `push.autoSetupRemote = true` включён (опционально)

---

## См. также

- [Git-ветка в приглашении bash](bash-prompt-git) — удобно видеть, в какой ветке вы находитесь
- [Практический гид по Bash](Практический-гид-по-Bash) — работа с `~/.bashrc`, переменными окружения