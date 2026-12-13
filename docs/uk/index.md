# Edge: спільний зворотний проксі

> 🇬🇧 [This page in English](../en/index.md) · ⬆️ [README](../../README.md)

`edge` — це Docker Compose-проєкт з одним сервісом, `caddy`. Це єдине на сервері, що має
опубліковані порти, а кожен додаток за ним доступний через Docker-мережу.

---

## 1. Чому проксі — окремий проєкт

- **Порти 80 і 443 може тримати лише один процес.** Двом додаткам на одному сервері потрібні одні
  вхідні двері, і вони не можуть належати жодному з них.
- **Додатки релізяться незалежно.** Поки Caddy жив усередині `deploy/`, реліз Cloche чи
  `docker compose down` вимикали б разом із собою всі інші сайти на сервері. Тепер життєвий цикл
  додатка торкається лише його власних контейнерів.
- **Одне місце для TLS.** Сертифікати всіх доменів, їх поновлення і ACME-акаунт живуть в одному
  томі, за однією конфігурацією.

---

## 2. Структура

```caddyfile
{
	email {$ACME_EMAIL}
}

(access_log) {
	log {
		output stderr
		format json
	}
}

import sites/*.caddy
```

`Caddyfile` містить лише спільне: адресу ACME-акаунта, сніпет `(access_log)` (один JSON-рядок на
запит у stderr для кожного сайту, що каже `import access_log`) та імпорт усіх файлів сайтів. Кожен
додаток має рівно один файл у `sites/`, названий його іменем, з усіма його іменами хостів і
маршрутами.

Домени беруться з оточення: `{$CLOCHE_DOMAIN}` — синтаксис змінних оточення Caddy, який
розв'язується на старті, а `docker-compose.yml` передає кожну змінну з `.env` у контейнер.
`Caddyfile` і `sites/` змонтовані лише для читання.

Що робить кожен хост Cloche і чому — `app.` і `logs.` з відрізаними шляхами інжесту Seq — описано
разом з рештою Cloche, у [Caddy і TLS](../../../deploy/docs/uk/04-edge/index.md).
`sites/trustgate.caddy` — спільний Zitadel на `{$TRUSTGATE_DOMAIN}`: `/` і `/ui/v2/login*` до Login
UI, усе інше до Zitadel через `h2c://`, бо його API говорять gRPC, — описано разом із TrustGate, у
[Дизайні](../../../trustgate/docs/uk/design.md#4-як-складені-частини).

---

## 3. Контракт із додатком

1. **Одна зовнішня bridge-мережа на додаток, з іменем `<app>_edge`.** Жодна сторона нею не володіє:
   `scripts/up.sh` створює кожну зовнішню мережу з `docker-compose.yml`, якої ще немає, а
   деплой-скрипт додатка робить те саме для своєї (`deploy/scripts/deploy.sh` створює
   `cloche_edge`, `trustgate/scripts/deploy.sh` — `trustgate_edge`).
2. **Додаток під'єднує лише те, що цього потребує**: сервіси, до яких проксує Caddy, і сервіси, яким
   треба звертатися до публічного імені — власного чи issuer TrustGate — через Caddy. Бази даних і
   внутрішні сервіси лишаються в приватних мережах додатка.
3. **Кожен upstream отримує унікальний мережевий аліас `<app>-<service>`** (`cloche-web`,
   `cloche-seq`, `trustgate-zitadel`, `trustgate-zitadel-login`), і файл сайту використовує лише їх.
   Caddy сидить у мережах кількох додатків одночасно; якщо у двох із них є сервіс `web`, голе ім'я
   розв'яжеться в той, який DNS Docker поверне першим.
4. **Додаток не публікує портів.** Caddy — єдиний вхід до нього.
5. **Додатки не бачать одне одного.** Кожна мережа `<app>_edge` з'єднує Caddy лише з одним
   додатком; у кількох мережах одночасно сидить тільки Caddy.

### Аліас issuer

Ідентичність — окремий додаток, TrustGate, у власній мережі `trustgate_edge`, і жоден продукт у цій
мережі не сидить. Продукт звертається до issuer так само, як браузер, — за публічним ім'ям, через
Caddy. Тому під'єднання Caddy і до `cloche_edge`, і до `ledger_edge` несуть аліас
`${TRUSTGATE_DOMAIN}`: коли `api` чи `billing` Cloche або `api` Ledger розв'язують
`trustgate.com.ua`, щоб отримати JWKS чи викликати API Zitadel, вони отримують адресу контейнера
Caddy, тож виклик проходить той самий TLS і маршрутизацію, що й браузерний, але не покидає хост.
Жоден стек не залежить від того, чи підтримує провайдер hairpin NAT.

Кожному продукту на цьому сервері, що входить через TrustGate, потрібен такий самий аліас у **його
власній** мережі — аліас Docker діє в межах мережі, а сервіси продукту бачать лише її. Приберіть
аліаси, якщо TrustGate колись переїде на іншу машину; тоді продукти звертатимуться до імені через
інтернет. Див. [Підключення продукту §8](../../../trustgate/docs/uk/products.md#8-аліас-в-edge).

### Додатки за цим проксі

| Додаток | Файл сайту | Мережа | Імена хостів | Upstream-и |
|---------|------------|--------|--------------|------------|
| Cloche | `sites/cloche.caddy` | `cloche_edge` | `{$CLOCHE_DOMAIN}`, `app.`, `logs.` | `cloche-web`, `cloche-seq` |
| TrustGate | `sites/trustgate.caddy` | `trustgate_edge` | `{$TRUSTGATE_DOMAIN}` | `trustgate-zitadel`, `trustgate-zitadel-login` |
| Ledger | `sites/ledger.caddy` | `ledger_edge` | `{$LEDGER_DOMAIN}`, `app.` | `ledger-web` |
| Home | `sites/home.caddy` | — (мережа хоста) | `{$HOME_DOMAIN}` | `host.docker.internal:8123` |

Ledger влаштований як Cloche, але без логів: один nginx-контейнер `web` віддає SPA з проксі `/api`
на кожному імені хоста. Його compose-файл винен цьому проксі зовнішню мережу `ledger_edge`, яку його
деплой-скрипт створює, якщо її немає, аліас `ledger-web` на `web` і свій `api` в `ledger_edge` без
аліасу — лише щоб розв'язувати `${TRUSTGATE_DOMAIN}` у Caddy: Ledger входить через TrustGate, у
власній організації (див. [аліас issuer](#аліас-issuer)). Поки цей стек не запущено, Caddy
відповідає `502` на іменах Ledger; сертифікати буде видано, щойно їхні DNS-записи вкажуть сюди.

Home — Home Assistant з `../SmartHome`. Він працює з `network_mode: host` (пошук пристроїв,
Bluetooth через D-Bus), тож не входить у жодну Docker-мережу: Caddy дістається його за адресою
`host.docker.internal:8123` — це ім'я `extra_hosts` прив'язує до шлюзу Docker-хоста. Home Assistant
має власний вхід, тож на сайті немає `basic_auth`; його `configuration.yaml` довіряє
`X-Forwarded-For` з діапазону бриджів Docker (`172.16.0.0/12`), звідки приходять з'єднання Caddy.
Порт 8123 відкритий на всіх інтерфейсах хоста: закрийте його у фаєрволі, інакше сторінка входу
доступна без TLS. Це єдиний застосунок, що лишає опублікований порт: його
`mosquitto` слухає 8883 (MQTT через TLS) для плат ESP32 — протокол, який Caddy не проксіює. Цей
лістенер використовує сертифікат, що Caddy видає для `HOME_DOMAIN`; його копіює з `caddy` цього
проєкту `copy-certs.sh` у SmartHome. Якщо перейменувати чи прибрати сайт, брокер лишиться із
сертифікатом, який ніхто не оновлює.

---

## 4. `.env`

| Змінна | | |
|--------|--|--|
| `ACME_EMAIL` | обов'язкова | Адреса акаунта Let's Encrypt: туди приходять попередження про закінчення терміну і повідомлення акаунта |
| `CLOCHE_DOMAIN` | обов'язкова | Зареєстрований домен Cloche. **Має дорівнювати `DOMAIN` у `deploy/.env`** — Cloche будує з того свої URL і CORS-origin, а Caddy обслуговує цей |
| `LEDGER_DOMAIN` | обов'язкова | Зареєстрований домен Ledger, `ledgercloud.bid`. Має дорівнювати домену, з яким налаштовано деплой самого Ledger |
| `TRUSTGATE_DOMAIN` | обов'язкова | Домен сервісу ідентичності, `trustgate.com.ua`: його обслуговує `sites/trustgate.caddy`, і він же — аліас issuer. **Має дорівнювати `TRUSTGATE_DOMAIN` у `trustgate/.env`** і issuer, з яким налаштовано кожен продукт (Cloche: `AUTH_DOMAIN` у `deploy/.env`). Розбіжність виглядає як сертифікат на хибне ім'я і продукти, що не дістаються issuer |
| `HOME_DOMAIN` | обов'язкова | Ім'я хоста Home, `home.trustgate.com.ua`. **Має дорівнювати `DOMAIN` у `SmartHome/.env`** — `copy-certs.sh` шукає сертифікат під цим ім'ям |

`chmod 600 .env`. Він у gitignore, як і кожен інший `.env`.

---

## 5. Додавання ще одного додатка

1. **DNS.** Спрямуйте A/AAAA-записи кожного імені хоста на цей сервер ще до першого старту —
   інакше Caddy повторюватиме спроби отримати сертифікат з затримкою, доки записи не з'являться.
2. **Compose-файл додатка.** Оголосіть мережу зовнішньою і дайте кожному upstream аліас; портів не
   публікуйте:

   ```yaml
   services:
     web:
       networks:
         edge:
           aliases:
             - other-web
   networks:
     edge:
       external: true
       name: other_edge
   ```

3. **`docker-compose.yml` тут.** Додайте мережу на верхньому рівні та в `caddy`, і передайте домен:

   ```yaml
   services:
     caddy:
       environment:
         OTHER_DOMAIN: ${OTHER_DOMAIN:?set OTHER_DOMAIN in edge/.env}
       networks:
         other:
   networks:
     other:
       external: true
       name: other_edge
   ```

4. **`.env` і `.env.example`.** Додайте `OTHER_DOMAIN`.
5. **`sites/other.caddy`.**

   ```caddyfile
   {$OTHER_DOMAIN} {
   	import access_log
   	reverse_proxy other-web:80
   }
   ```

6. **`./scripts/up.sh`.** Він створить `other_edge`, якщо її немає, перестворить Caddy з новою
   мережею і перезавантажить конфігурацію.

---

## 6. Експлуатація

`scripts/up.sh` — це весь робочий процес: і для першого старту, і для зміни Caddyfile, і для
оновлення образу:

1. відмовляється працювати без `.env`;
2. створює кожну зовнішню мережу з `docker-compose.yml`, якої не існує;
3. `docker compose pull`;
4. `docker compose run --rm validate`;
5. `docker compose up -d --remove-orphans`, потім `caddy reload`.

`validate` — другий сервіс у `docker-compose.yml`, у профілі `tools`, тож `up` його ніколи не
запускає: щойно стягнутий образ, те саме оточення і ті самі `Caddyfile` і `sites/`, але без мережі й
портів; він виконує `caddy validate`. Він іде **до** `up -d`, бо `up -d` перестворює Caddy щоразу,
коли змінилися його оточення чи образ, а перестворений Caddy, що не може завантажити конфігурацію,
перезапускається по колу й кладе з собою всі сайти на сервері. Перевірка всередині запущеного
контейнера запізнилася б саме для найболючіших змін — нової змінної в `.env`, наприклад пароля там,
де має бути хеш. Конфігурація, що не пройшла перевірку, зупиняє скрипт, і запущений Caddy далі
обслуговує стару.

Reload потрібен, бо `Caddyfile` і `sites/` — bind-монтування: compose не бачить зміни їхнього
вмісту, тож `up -d` не чіпає запущений Caddy. Reload підміняє конфігурацію без рестарту й без
розірваних з'єднань.

```bash
docker compose logs -f caddy                                                     # видача, поновлення, помилки
docker compose run --rm validate
docker compose exec caddy caddy reload  --config /etc/caddy/Caddyfile
```

| Том | Вміст | Якщо його втратити |
|-----|-------|--------------------|
| `edge_caddy_data` | Сертифікати всіх доменів і ключ ACME-акаунта | Caddy перевидасть усе на наступному старті, але повторювана втрата впреться в ліміт Let's Encrypt — 50 сертифікатів на зареєстрований домен за тиждень |
| `edge_caddy_config` | Автозбережена конфігурація Caddy | Нешкідливо |

**Оновлення Caddy.** `caddy:2-alpine` іде за останньою 2.x; `./scripts/up.sh` стягує образ і
перестворює контейнер, якщо той змінився.

---

## 7. Логи

`vector` Cloche читає вивід цього Caddy з Docker-сокета, розпізнаючи його за лейблами
`com.docker.compose.project=edge` і `com.docker.compose.service=caddy`. Рядки access-логу
лишаються, лише якщо хост запиту — `DOMAIN` Cloche або один з його піддоменів, тож трафік інших
додатків ніколи не потрапляє в Seq Cloche. Решта рядків Caddy — видача сертифікатів, поновлення,
помилки — відправляються повністю, для всіх доменів. Див. [Логи](../../../deploy/docs/uk/07-operations/index.md#4-логи)
Cloche.

Власного сервера логів у Ledger і TrustGate немає: їхні запити є в access-лозі цього Caddy, їх
читають через `docker compose logs caddy` тут. Власні логи Zitadel читають у `trustgate/` через
`docker compose logs zitadel`.

---

## 8. Перехід від Caddy всередині `deploy/`

Обидва Caddy хочуть 80 і 443, тож старий має зникнути до старту нового:

```bash
cd deploy && ./scripts/deploy.sh   # створює cloche_edge, прибирає осиротілий caddy
cd ../edge && ./scripts/up.sh      # спільний Caddy забирає 80 і 443
docker volume rm cloche_caddy_data cloche_caddy_config
```

Між двома командами сайти недоступні, а сертифікати видаються наново, а не переносяться —
прийнятно, поки Cloche не запущено.

---

## 9. Діагностика

| Симптом | Причина |
|---------|---------|
| `502 Bad Gateway` | Upstream не в мережі `<app>_edge` свого додатка, або його аліас відрізняється від того, що в `sites/<app>.caddy`. `docker network inspect cloche_edge` показує учасників і їхні аліаси |
| `network cloche_edge declared as external, but could not be found` | Мережі ще немає. Її створює `./scripts/up.sh` або деплой-скрипт додатка |
| `port is already allocated` на 80/443 | Порти тримає щось інше — зазвичай старий Caddy з `deploy/`; див. §8 |
| API продукту не дістається `TRUSTGATE_DOMAIN` зсередини свого контейнера | На під'єднанні Caddy до мережі цього продукту немає аліасу `${TRUSTGATE_DOMAIN}`, або сервіс, що викликає, не в ній; див. [аліас issuer](#аліас-issuer) |
| `400 Bad Request` на Home, а Home Assistant пише в лог `A request from a reverse proxy was received from …, but your HTTP integration is not set-up for reverse proxies` | Адреса, з якої приходить Caddy, поза `trusted_proxies` у `SmartHome/homeassistant/config/configuration.yaml` — Docker отримав інший пул адрес. Додайте адресу з логу і перезапустіть Home Assistant |
| `502 Bad Gateway` на Home | Home Assistant не запущено або він не слухає 8123 на хості, чи фаєрвол відкидає трафік з Docker-бриджа до хоста |
