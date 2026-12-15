# Easy Breezy — развёртывание (ansible + docker compose)

Целевой сервер (Raspberry Pi 4, Raspberry Pi OS/Debian) получает
версионированные docker-образы с dev-машины по ssh — без registry.
Управляет сервисом systemd-юнит поверх `docker compose`; самолечение —
таймер с health-чеком (`deploy/systemd/`).

## Разово

```bash
cp deploy/ansible/inventory.example.yml deploy/ansible/inventory.yml  # и заполнить
make provision        # docker, каталоги, юниты, заготовки конфигов
# на хосте: заполнить /opt/easy-breezy/.env (обязательно EB_TIMEZONE!)
#           и /opt/easy-breezy/frpc.toml (токен VPS)
```

## Каждый релиз

```bash
make release VERSION=x.y.z   # bump версии (pyproject + __init__), uv.lock,
                             # коммит + тег vx.y.z
make deploy VERSION=x.y.z    # build-ui → buildx arm64 → save|ssh|load →
                             # переключение версии → health-гейт → автооткат
```

Откат руками — деплой предыдущей версии: `make deploy VERSION=<прежняя>`
(образ уже загружен на хосте, сборка и доставка пройдут быстро, load —
идемпотентен).

## Раскладка на сервере

```text
/opt/easy-breezy/
├── docker-compose.yml   # копия deploy/docker/docker-compose.yml
├── deploy.env           # EB_IMAGE_VERSION=x.y.z + COMPOSE_PROFILES=tunnel,lan
├── .env                 # конфигурация приложения (EB_*)
├── frpc.toml            # туннель до VPS (профиль tunnel)
├── nginx/               # конфиг LAN-входа (профиль lan)
├── mosquitto/           # брокер датчиков (профиль mqtt): config/ + data/
├── tls/                 # копия боевого серта, 0700 (eb-cert-sync.sh)
├── backup/age.key       # ключ шифрования ночного бэкапа, 0600 (копия у владельца)
├── backup-offsite.env   # куда и сколько хранить (пишет provision)
├── backups/offsite/     # последние зашифрованные архивы инсталляции
└── data/                # БД, бэкапы, VAPID-ключи (bind-mount в контейнер)
```

## Бэкап на VPS

Раз в ночь вся инсталляция (БД, `.env` и конфиги, ключи пушей, TLS,
сопряжения BlueZ) шифруется age и зеркалится на VPS — состав,
восстановление и проверка в `docs/runbook.md`, «Ночной бэкап всей
инсталляции на VPS». Включается группой `backup_vps` в inventory
(пример в `inventory.example.yml`) и `make provision`: на VPS заводится
пользователь `eb-backup`, ключу NUC разрешён только `rrsync -wo`. Ключ age
создаётся на NUC при первом прогоне, копия ложится на машину владельца в
`~/.config/easy-breezy/backup-age.key` — её стоит сохранить ещё и в
менеджер паролей.

## Брокер датчиков (Mosquitto)

Профиль `mqtt`: брокер слушает `1883` в LAN — туда шлют показания Wi-Fi
датчики (Qingping по «Self-built MQTT», [docs/qingping.md](../../docs/qingping.md)).
Наружу через frp не пробрасывается, анонимный доступ запрещён.

Всё делает `make provision`: доставляет конфиг и ACL, включает профиль
`mqtt` в `deploy.env` и запускает `deploy/mosquitto/eb-mqtt-setup.sh`.
Скрипт дописывает в `.env` недостающие пароли (существующие не трогает —
на них уже настроены датчики) и пересобирает хэши `mosquitto/config/passwd`:

| Переменная `.env` | Кто | Права |
|---|---|---|
| `EB_MQTT_URL=mqtt://easy-breezy:<пароль>@127.0.0.1:1883` | сервис | читает всё, пишет `qingping/+/down` |
| `EB_MQTT_DEVICE_PASSWORD=<пароль>` | датчики, логин `qingping` | пишет `qingping/+/up`, читает `qingping/+/down` |

Пароль датчиков для портала Qingping: `grep EB_MQTT_DEVICE_PASSWORD
/opt/easy-breezy/.env`. Новый `EB_MQTT_URL` сервис подхватит после
`make deploy` или `systemctl restart easy-breezy`. Сменить пароль датчиков —
поправить `.env` и повторить `make provision` (датчики придётся
перенастроить на портале и сбросить).

## LAN без интернета

Домашние устройства ходят на тот же домен, но напрямую в NUC: приложение
работает, пока жива локальная сеть, — интернет нужен только облачному CO₂,
пушам и голосу Яндекса. Два условия, оба разовые.

**1. DNS.** На роутере — статическая запись `easy-breezy.duckdns.org` → IP
NUC (MikroTik: `/ip dns static add name=easy-breezy.duckdns.org
address=<IP>`). Запись нужна на том устройстве, которое раздаёт DNS
телефонам; если точка доступа своя, то и на ней. Снаружи домен
по-прежнему резолвится в VPS — origin один, cookie и кэш PWA общие.

**2. Сертификат.** Самоподписанный не подойдёт: на домене HSTS, Chrome не
даст обойти ошибку, а TWA не запустится. Серт выпускает certbot на VPS
(ADR-0006), NUC забирает копию по ssh — ключ на VPS умеет ровно одно:

```bash
# на NUC (root): ключ только для этой задачи
ssh-keygen -t ed25519 -N "" -C eb-cert-sync@nuc -f /root/.ssh/eb-cert
ssh-keyscan -p <порт> <VPS> >> /root/.ssh/known_hosts

# на VPS: скрипт выдачи и forced command в authorized_keys
install -m 0755 /dev/stdin /usr/local/bin/eb-cert-dump <<'SH'
#!/bin/sh
set -eu
exec tar czhf - -C /etc/letsencrypt/live/easy-breezy.duckdns.org \
    fullchain.pem privkey.pem
SH
echo 'command="/usr/local/bin/eb-cert-dump",restrict ssh-ed25519 AAAA…' \
    >> ~/.ssh/authorized_keys
```

`restrict` запрещает ключу всё остальное — ни шелла, ни проброса портов;
`-h` в tar разыменовывает симлинки `live/`. Дальше на NUC:

```bash
systemctl start easy-breezy-cert-sync.service   # первая доставка
journalctl -t eb-cert-sync -n 5
systemctl restart easy-breezy.service           # поднимет nginx-контейнер
curl --resolve easy-breezy.duckdns.org:443:<IP NUC> \
    https://easy-breezy.duckdns.org/api/system/health
```

Таймер `easy-breezy-cert-sync.timer` ходит за сертом раз в сутки и
перезагружает nginx только при изменении файлов. Если копия протухает
(< 20 дней) или VPS недоступен со старым сертом — юнит падает и виден в
`systemctl --failed`: это единственный сигнал о сломавшемся продлении,
писем Let's Encrypt больше не шлёт.

## BLE: радио и супервизорный таймаут

Замер 2026-09-14 на боевом NUC (адаптер Intel AX210, внутренние антенны).
Устойчивость связи оказалась функцией одного параметра — уровня сигнала:

| Бризер | RSSI | Онлайн (57 мин) | Разрывов |
|---|---|---|---|
| Спальня `EB:B5` | −72 dBm | 99.6 % | 0 |
| Гостиная `EC` | −84 dBm | 79.5 % | 62 |
| Детская `D0` | −88 dBm | 52.0 % | 103 |

Коды разрыва (HCI-трассировка `btmon`, 4 минуты, только детская):
`0x3e` Connection Failed to be Established ×7, `0x08` Connection Timeout ×5,
`0x13` Remote User Terminated ×4 (бризер рвёт связь сам — вероятен
конкурирующий центральный, приложение Tion), `0x16` наши закрытия ×3.

Усугублял дефолт ядра: соединения устанавливались с **супервизорным
таймаутом 420 мс** при интервале 45 мс — девять пропущенных пакетов
подряд, и линк мёртв. На границе чувствительности это происходит
постоянно. Лечится `ConnectionSupervisionTimeout=500` (5 с) в секции
`[LE]` файла `/etc/bluetooth/main.conf` — ставит `provision.yml`, хендлер
перезапускает `bluetooth.service`.

Полевой факт: **на линке получается 4 с, а не 5** — как только соединение
перестаёт умирать на первой секунде, бризер успевает прислать запрос своих
предпочтительных параметров (интервал 75 мс, таймаут 4000 мс), а BlueZ
параметры устройства ставит выше дефолта адаптера. Раньше он до этого
просто не доживал.

Результат за 45 минут после правки: **все три бризера 100 % онлайн, ноль
разрывов, ноль пропущенных опросов**, телеметрия ровно по 534 замера на
каждое устройство. Было — у детской 103 разрыва за час и медианная сессия
15 секунд.

Радио это не лечит: RSSI прежний, потолок задаёт он. Если разрывы
вернутся — следующий шаг USB-донгл с антенной на удлинителе (реалистично
+10…20 dB), проверка: `sudo btmgmt conn-info -t 2 <MAC>`.

BLE: контейнер в host-сети с монтированием `/var/run/dbus` — работает
через BlueZ хоста; бонды бризеров живут на хосте (сопрягать после переезда).

## Общий слой VPS (`vps.yml`, роль `vps_base`)

На VPS (Senko) живут easy-breezy, hmd (`home-media-dl-automation`) и workspace-management. Общее — sshd,
UFW, автообновления, frps — ведёт роль `vps_base`; она одинакова во всех трёх репозиториях (копия как есть,
источник — `home-media-dl-automation/deploy/ansible/roles/vps_base`). Принцип — **только добавлять**:

- каждое приложение кладёт регистрацию в `/etc/vps-base/apps/<имя>.json` (порты UFW и frps);
- роль открывает объединение всех регистраций и того, что уже стоит; чужое не удаляет, токен frps
  сохраняет, `allowPorts` только растёт;
- жёсткость sshd проверяется по `sshd -T`; drop-in `00-easy-breezy.conf` ведёт этот репозиторий
  (`vps_base_ssh_dropin`), hmd и workspace-management его только проверяют.

```bash
# бэкап того, что трогает роль
ssh private-senko 'umask 077; tar czf /root/backup-before-vps-base-$(date +%Y%m%d-%H%M%S).tgz \
  /etc/ssh/sshd_config.d /etc/frp /etc/systemd/system/frps.service /etc/ufw /etc/vps-base'
make vps-check   # что изменится
make vps         # применить — один прогон (у VPS одно ядро; лишние прогоны заметно грузят VPN)
```

Применено 2026-11-06: регистрация `easy-breezy.json` (UFW 80/443/7000, frps 18000) и в `00-easy-breezy.conf` —
шапка роли и `ExposeAuthInfo yes` (её же пишет `deploy/vps/restore.py`). **34666/udp не регистрировать**:
ru-exit (разворот через NUC) отвергнут 2026-11-05, его остатки, включая это правило UFW, убирает
workspace-management (роль `senko_legacy`) — роль `vps_base` только добавляет и вернула бы порт при каждом
прогоне. Порт в первом применении был — правило удалено, UFW сверен с бэкапом до применения.

**Общий HTTPS.** Эталон Senko — `../nginx/easy-breezy-vps.conf.j2`, а не пример отдельного VPS.
Шаблон собирает `workspace-management`: при `vps_shared_https=true` вместо публичного 443
используется `/etc/nginx/snippets/ws-breezy.inc`. Оставить единственную карту `$connection_upgrade`,
HTTP-01 в `/var/www/letsencrypt` и продление через webroot без installer. Не применять `certbot --nginx`.
На NUC сохранять `docker-compose.override.yml`, дополнительные монтирования и соседние файлы
в `nginx/` при штатном развёртывании. Пересоздание nginx прерывает все его входы.

**Не восстанавливать общий VPS через старый `deploy/vps` (capture/restore).** Снимок от 2026-10-08 знает только frps-порт 18000 и не
знает hmd: восстановление им без правки потеряло бы 18001 (hmd) и 18022, nginx/fail2ban hmd, пользователя
`hmd-proxy` и ключ выдачи сертификата. Нужен согласованный снимок всех сайтов, правил, регистраций
и этапа FRP. Проверить в изоляции `libnginx-mod-stream`, каталог сокета, сертификаты,
источники цепочек, `nginx -t`, HTTP-01 и соответствие назначения на NUC.
Повтор роли `vps_base` вернёт порты, но не заменит такое восстановление. Amnezia в UFW
открыта только для IPv6 (IPv4 публикует Docker) — поэтому в регистрации её нет.

