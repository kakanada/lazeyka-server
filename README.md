# «Лазейка»: узел на сервере

Готовый набор для своего узла «Лазейки» на чистой Ubuntu: сборка, служба
systemd, самоподписанный сертификат, страницы панели и кабинета, проверка.
В репозитории нет секретов, баз и ключей — только программа, страницы и
скрипты.

- Версия набора: см. [`VERSION`](VERSION).
- Лицензия: MIT, см. [`LICENSE`](LICENSE).
- ПК-клиент: [kakanada/lazeyka-desktop](https://github.com/kakanada/lazeyka-desktop).
- Android-клиент и админка: [kakanada/lazeyka-mobile](https://github.com/kakanada/lazeyka-mobile).

---

## 1. Что получится

Один узел, который:

- слушает TLS на `:18443` и принимает цепочки протокола MPX1 (v1 и v2);
- отдаёт админ-панель (`/admin`) и кабинет клиента (`/portal`);
- умеет быть промежуточным звеном цепочки и выходным узлом;
- прикрывается правдоподобным ответом на трафик без ключа («маскировка»);
- обновляется из панели, если указан `update_url` другого узла.

Через узел ходит трафик клиентов; сам по себе он не «включает VPN» и не
меняет сеть компьютера.

Нужен сервер (VPS) с Ubuntu 22.04/24.04, 1 ядром, 512 МБ RAM, 5 ГБ диска,
root-доступом и открытым входящим портом `18443/tcp`. **Порт 443 не
занимайте** — на многих серверах там уже nginx или другой сайт.

---

## 2. Как скачать

Два способа, оба дают одно и то же:

1. **Готовый архив из Releases** — откройте
   [Releases](https://github.com/kakanada/lazeyka-server/releases), скачайте
   `lazeyka-server-kit-v0.5.11.tar.gz` и распакуйте на сервере:

   ```sh
   tar xzf lazeyka-server-kit-v0.5.11.tar.gz
   cd lazeyka-server-kit-v0.5.11
   ```

2. **Git**:

   ```sh
   sudo apt-get update && sudo apt-get install -y git
   git clone https://github.com/kakanada/lazeyka-server.git lazeyka-server
   cd lazeyka-server
   ```

В архиве лежит готовый бинарник сервера (`myproxy-server`, Linux x86-64),
поэтому собирать ничего не нужно.

---

## 3. Быстрый старт

```sh
# на сервере, от root, в распакованном каталоге
sudo BINARY=./myproxy-server bash install.sh
```

Если сервер должен работать по домену, заранее направьте A-запись домена на
IP сервера и запускайте так:

```sh
sudo DOMAIN=node.example.org PUBLIC_IP=203.0.113.10 BINARY=./myproxy-server bash install.sh
```

Скрипт поставит зависимости, разложит программу и страницы, сделает
сертификат, поставит службу `myproxy`, запустит её, проверит ответ и
напечатает:

- адрес панели `https://<домен-или-IP>:18443/admin`;
- адрес кабинета `https://<домен-или-IP>:18443/portal`;
- одноразовый пароль администратора (показан один раз — сохраните).

Если ответа нет, скрипт покажет журнал службы и завершится с ошибкой.

---

## 4. Установка по шагам (вручную)

### 4.1. Зависимости

```sh
sudo apt-get update
sudo apt-get install -y curl openssl ca-certificates libssl3 libsqlite3-0 \
                        libqt6core6
```

`libqt6core6` нужен, потому что HTTP-слой сервера (панель, кабинет,
админ-API) написан на Qt Core. Тяжёлый Qt Widgets не требуется.

Если хотите собирать сервер сами, дополнительно:

```sh
sudo apt-get install -y build-essential pkg-config libssl-dev libsqlite3-dev \
                        qt6-base-dev
```

### 4.2. Сборка (необязательно)

Исходники сервера в этот репозиторий не входят: здесь только готовый
бинарник из Releases. Готовый `myproxy-server` уже лежит в архиве релиза —
собирать нужно, только если вы меняете код.

### 4.3. Установка скриптом

```sh
cd lazeyka-server-kit-v0.5.11
sudo BINARY=./myproxy-server bash install.sh
```

Скрипт можно запускать повторно: он не перезаписывает существующий
сертификат и обновляет программу/страницы. Каталог данных при этом не
трогается.

Полезные переменные (полный список — в начале `install.sh`):

| Переменная | По умолчанию | Зачем |
|---|---|---|
| `PREFIX` | `/opt/lazeyka` | программа и страницы |
| `DATA_DIR` | `/var/lib/lazeyka` | база, ключи, сертификат |
| `PORT` | `18443` | порт TLS для клиентов |
| `MANAGE_PORT` | `19090` | локальный порт управления |
| `DOMAIN` | адрес IP | TLS-имя и SAN сертификата |
| `PUBLIC_IP` | первый IPv4 | адрес, который попадает в ключи слотов |
| `BINARY` | сборка | готовый бинарник вместо сборки |

Примеры: `examples/myproxy.env.example`, `examples/myproxy.service.example`.

### 4.4. Сертификат

`install.sh` делает самоподписанный сертификат на домен или IP. Отдельно:

```sh
sudo /opt/lazeyka/generate-cert.sh node.example.org /var/lib/lazeyka/data/certs
sudo systemctl restart myproxy
```

Для настоящего домена лучше Let's Encrypt: получите `fullchain.pem` и
`privkey.pem` и положите их как
`/var/lib/lazeyka/data/certs/server.crt` и `server.key` (владелец — пользователь
службы, ключ `0600`), затем перезапустите `myproxy`.

### 4.5. Порты и файрвол

```sh
sudo ufw allow 18443/tcp     # если включён ufw
```

Порт управления (`19090`) слушает только `127.0.0.1` — наружу его не
открывайте. 443 и чужие сайты не трогайте.

---

## 5. Первая настройка в панели

1. Откройте `https://<домен-или-IP>:18443/admin`, войдите: логин `admin`,
   пароль — тот одноразовый из установки. Пароль можно сменить там же.
2. Вкладка «Узел»: проверьте имя узла, «Адрес подключения клиентов» (IP или
   домен, который увидят клиенты), домены, профили маскировки, при
   необходимости — «Маскировка без ключа» и редирект прочего трафика.
3. Вкладка «Клиенты»: создайте клиента, затем слоты. Ключ слота и QR-код
   скачиваются в кабинете (`/portal`) под логином клиента.
4. Один слот может работать сразу на телефоне и на ПК; отдельные слоты нужны
   только для раздельного учёта трафика.

Если узел — звено цепочки, его адрес/порт указываются в объявлении клиента
автоматически из ключа слота. Для выходного узла ничего дополнительно
включать не нужно.

---

## 6. Проверка

```sh
/opt/lazeyka/check.sh
```

Скрипт проверяет: файлы, активность службы, ответ `/api/v1/version`, страницы
`/admin` и `/portal`, срок сертификата, права на ключ, место на диске и
последние строки журнала. Код возврата `0` — всё хорошо, `1` — есть проблемы.

Журнал службы:

```sh
journalctl -u myproxy -n 100 --no-pager
```

---

## 7. Обновление

**Из панели.** Вкладка «Узел» → блок «ПО узла»: там версия узла, версия
источника (`update_url`, по умолчанию — другой узел сети) и кнопка обновления.
Узел скачивает бинарник и страницы, сверяет `sha256`, перезапускает только
`myproxy`; каталог `data/` не трогается. Для этого в юните не должно быть
`NoNewPrivileges=true`.

**Вручную, с бэкапом.** Скачайте новый архив из
[Releases](https://github.com/kakanada/lazeyka-server/releases) и:

```sh
sudo systemctl stop myproxy
sudo cp /opt/lazeyka/myproxy-server /opt/lazeyka/myproxy-server.bak-$(date +%Y%m%d-%H%M%S)
sudo cp новый/myproxy-server /opt/lazeyka/myproxy-server
sudo cp -r новый/web/. /opt/lazeyka/web/
sudo chown -R lazeyka:lazeyka /var/lib/lazeyka /opt/lazeyka
sudo systemctl start myproxy
/opt/lazeyka/check.sh
```

Сначала обновляйте узел-источник обновлений, потом остальные.

**Свой источник обновлений.** В сборке по умолчанию задан адрес источника
обновлений проекта — это тот узел, с которого другие узлы забирают новую
версию. Если вы разворачиваете свой узел отдельно от сети проекта, укажите
свой источник: панель → «Узел» → «ПО узла» → поле `update_url` (например,
`https://ваш-узел:18443`). Пока поле не задано, узел будет предлагать
обновление с источника по умолчанию.

---

## 8. Бэкап и восстановление

Бэкапить достаточно каталог данных:

```sh
sudo tar czf lazeyka-backup-$(date +%Y%m%d).tgz -C /var/lib/lazeyka data
```

В нём: `node.db` (клиенты, слоты, настройки), `management.key` (ключ
админ-API), `certs/` (сертификат и ключ), `release/` (раздаваемые файлы).
Это секреты: не выкладывайте бэкап в публичный репозиторий.

Восстановление: распаковать в `DATA_DIR`, выставить владельца
(`chown -R lazeyka:lazeyka /var/lib/lazeyka`), перезапустить службу.

---

## 9. Удаление

```sh
sudo systemctl disable --now myproxy
sudo rm -f /etc/systemd/system/myproxy.service
sudo systemctl daemon-reload
sudo rm -rf /opt/lazeyka
# каталог данных удаляйте осознанно: там ключи и база
sudo rm -rf /var/lib/lazeyka
sudo userdel lazeyka
```

---

## 10. Частые проблемы

| Симптом | Причина и что делать |
|---|---|
| `install.sh`: «служба не отвечает» | смотрите `journalctl -u myproxy -n 50`; чаще всего занят порт или нет сертификата |
| `bind: address already in use` | порт `18443` занят: поменяйте `PORT` или освободите порт (не трогайте чужой 443) |
| Панель/кабинет отдают 404 | не скопированы страницы: проверьте `PREFIX/web/panel/admin.html` |
| Клиенты не подключаются по домену | DNS домена не указывает на этот IP или сертификат выпущен на другое имя |
| «Не удалось загрузить сертификат TLS» | нет `DATA_DIR/data/certs/server.crt` или `server.key`; сделайте `generate-cert.sh` |
| `libQt6Core.so.6: cannot open shared object file` | не установлен `libqt6core6` |
| Обновление из панели не срабатывает | в юните стоит `NoNewPrivileges=true` — уберите и `systemctl daemon-reload` |
| Высокая нагрузка/мало памяти | узлу хватает 512 МБ |

---

## 11. Состав архива

```
lazeyka-server-kit-v0.5.11/
  myproxy-server             готовый сервер (Linux x86-64, 0.5.11)
  install.sh                 установка на чистую Ubuntu
  generate-cert.sh           самоподписанный сертификат (SAN домен/IP)
  check.sh                   проверка установленного узла
  systemd/myproxy.service    шаблон юнита
  examples/                  примеры переменных и юнита
  web/panel/                 админ-панель и кабинет (admin.html, portal.html)
  web/decoy/                 страница-заглушка для маскировки
  README.md  LICENSE  VERSION
```

Секретов, баз и ключей слотов в каталоге нет и быть не должно.

---

## 12. Требования к серверу (сводка)

| Что | Значение |
|---|---|
| ОС | Ubuntu 22.04 / 24.04 (Debian тоже подойдёт), x86-64 |
| Ядро / память | 1 ядро, 512 МБ RAM |
| Диск | 5 ГБ |
| Доступ | root или sudo |
| Входящий порт | `18443/tcp` |
| Пакеты | `libssl3`, `libsqlite3-0`, `libqt6core6`, `curl`, `openssl` |
| Порт 443 | не занимать: там может быть чужой сайт |

---

## 13. Ссылки

- ПК-клиент (Windows): [kakanada/lazeyka-desktop](https://github.com/kakanada/lazeyka-desktop)
- Android-клиент и админка: [kakanada/lazeyka-mobile](https://github.com/kakanada/lazeyka-mobile)
- Все выпуски узла: [Releases](https://github.com/kakanada/lazeyka-server/releases)
