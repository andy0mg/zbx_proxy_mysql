# Zabbix Proxy + MySQL (Docker Compose)

Готовый минимальный деплой:
- `zabbix/zabbix-proxy-mysql:alpine-7.0-latest`
- `mysql:8.0`
- активный режим proxy (`ZBX_PROXYMODE=0`)
- TLS PSK для связи proxy -> Zabbix Server

## Что в проекте

- `docker-compose.yml` — сервисы `mysql-server` и `zabbix-proxy`
- `.env.example` — шаблон переменных
- `enc/.gitkeep` — папка для PSK-файла
- `.gitignore` — исключает секреты (`.env`, `enc/*.psk`)
- `githooks/commit-msg` — опционально убирает из сообщения коммита лишние строки `Co-authored-by`, которые иногда добавляют инструменты разработки (см. раздел Git ниже)

## 0) Зависимости (Linux)

Нужны: `docker`, `docker compose` (plugin), `openssl`.

Проверка:

```bash
docker --version
docker compose version
openssl version
```

Установка для Debian/Ubuntu (`apt`):

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2 openssl
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

Установка для RHEL/CentOS/Alma/Rocky:

`dnf`:

```bash
sudo dnf install -y docker docker-compose-plugin openssl
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

`yum`:

```bash
sudo yum install -y docker docker-compose-plugin openssl
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

После добавления в группу `docker` перелогиньтесь.

### Вариант: официальный репозиторий Docker (рекомендуется)

Если нужна более свежая версия Docker/Compose, ставьте из официального репозитория.

Debian/Ubuntu:

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg openssl
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin openssl
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

RHEL/CentOS/Alma/Rocky (`dnf`):

```bash
sudo dnf -y install dnf-plugins-core openssl
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

## 1) Подготовка переменных

Скопируйте шаблон:

```bash
cp .env.example .env
```

Заполните `.env`:
- `ZBX_HOSTNAME` — имя proxy в Zabbix
- `ZBX_SERVER_HOST` — адрес сервера Zabbix в формате `host:port`
- пароли MySQL

## 2) Сгенерировать PSK-файл

Создайте файл `enc/zabbix_proxy.psk` (hex-строка, 32 байта = 64 hex-символа).

```bash
openssl rand -hex 32 > enc/zabbix_proxy.psk
```

## 3) Настроить Proxy в Zabbix Server

В веб-интерфейсе Zabbix:
1. `Administration -> Proxies`
2. Создайте proxy с тем же `Hostname`, что в `ZBX_HOSTNAME`
3. Включите PSK и укажите:
   - PSK identity = `ZBX_TLSPSKIDENTITY`
   - PSK key = содержимое `enc/zabbix_proxy.psk`

## 4) Запуск

```bash
docker compose up -d
```

Проверка логов:

```bash
docker compose logs -f zabbix-proxy
```

Ожидаемый признак успешного старта: `proxy #0 started`.

## Git: хук для текста коммита

Некоторые редакторы или плагины могут автоматически дописывать в конец сообщения коммита строки `Co-authored-by: ...`. Хук удаляет типовой такой трейлер, чтобы он не попадал в историю. Включите его один раз (после `git clone` — снова в каталоге репозитория):

```bash
git config core.hooksPath githooks
chmod +x githooks/commit-msg
```

Если такой коммит уже ушёл в удалённый репозиторий, исправьте последний коммит и выполните принудительный push (осторожно на общих ветках): `git commit --amend`, затем `git push --force-with-lease`.

## Полезно знать

- Для active proxy проброс порта `10051` наружу не требуется.
- База MySQL хранится в томе `mysql_data`.
- Путь PSK внутри контейнера: `/var/lib/zabbix/enc/zabbix_proxy.psk`.
