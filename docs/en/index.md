# Edge: the shared reverse proxy

> 🇺🇦 [Ця сторінка українською](../uk/index.md) · ⬆️ [README](../../README.md)

`edge` is a Docker Compose project with a single service, `caddy`. It is the only thing on the
server with published ports, and every application behind it is reached over a Docker network.

---

## 1. Why the proxy is its own project

- **Only one process can own 80 and 443.** Two applications on one server need one front door, and
  it cannot belong to either of them.
- **Applications are released independently.** While Caddy lived inside `deploy/`, a Cloche release
  or `docker compose down` would have taken every other site on the server offline with it. Now an
  application's lifecycle touches only its own containers.
- **One place for TLS.** Every domain's certificates, renewals and the ACME account live in one
  volume, behind one configuration.

---

## 2. Layout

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

`Caddyfile` holds only what is shared: the ACME account address, the `(access_log)` snippet (one
JSON line per request to stderr, for any site that says `import access_log`) and the import of every
site file. Each application has exactly one file in `sites/`, named after it, holding all of its
host names and routes.

Domains come from the environment: `{$CLOCHE_DOMAIN}` is Caddy's environment-variable syntax,
resolved at start-up, and `docker-compose.yml` passes each variable from `.env` into the container.
Both `Caddyfile` and `sites/` are mounted read-only.

What each Cloche host does and why — `app.`, and `logs.` with Seq's ingestion paths cut off — is
documented with the rest of Cloche, in [Caddy and TLS](../../../deploy/docs/en/04-edge/index.md).
`sites/trustgate.caddy` — the shared Zitadel on `{$TRUSTGATE_DOMAIN}`, `/` and `/ui/v2/login*` to the
Login UI, everything else to Zitadel over `h2c://` because its APIs speak gRPC — is documented with
TrustGate, in [Design](../../../trustgate/docs/en/design.md#4-how-the-pieces-fit).

---

## 3. The contract with an application

1. **One external bridge network per application, named `<app>_edge`.** Neither side owns it:
   `scripts/up.sh` creates every external network listed in `docker-compose.yml` that does not exist
   yet, and the application's deploy script does the same for its own (`deploy/scripts/deploy.sh`
   creates `cloche_edge`, `trustgate/scripts/deploy.sh` creates `trustgate_edge`).
2. **The application attaches only what needs it**: the services Caddy proxies to, and the services
   that must reach a public name — its own, or TrustGate's issuer — through Caddy. Databases and
   internal services stay on the application's private networks.
3. **Every upstream gets a unique network alias, `<app>-<service>`** (`cloche-web`, `cloche-seq`,
   `trustgate-zitadel`, `trustgate-zitadel-login`), and the site file uses only those. Caddy sits on
   several applications' networks at once; if two of them both have a service called `web`, the bare
   name resolves to whichever Docker's DNS returns first.
4. **The application publishes no ports.** Caddy is its only way in.
5. **Applications cannot reach each other.** Each `<app>_edge` network joins Caddy to one
   application only; only Caddy is on more than one.

### The issuer alias

Identity is its own application, TrustGate, on its own network `trustgate_edge` — and no product is
on that network. A product reaches the issuer the way a browser does, by its public name, through
Caddy. Caddy's attachments to `cloche_edge` and `ledger_edge` therefore both carry the alias
`${TRUSTGATE_DOMAIN}`: when Cloche's `api` or `billing`, or Ledger's `api`, resolves
`trustgate.com.ua` to fetch the JWKS or call Zitadel's API, it gets Caddy's container address, so
the call goes through the same TLS and routing as a browser's but never leaves the host. Neither
stack depends on the provider supporting hairpin NAT.

Every product on this server that signs in through TrustGate needs the same alias on **its own**
network — a Docker alias is per network, and its services see only that one. Remove the aliases if
TrustGate ever moves to another machine; products then reach the name over the internet.
See [Onboarding a product §8](../../../trustgate/docs/en/products.md#8-the-edge-alias).

### Applications on this proxy

| Application | Site file | Network | Host names | Upstreams |
|-------------|-----------|---------|------------|-----------|
| Cloche | `sites/cloche.caddy` | `cloche_edge` | `{$CLOCHE_DOMAIN}`, `app.`, `logs.` | `cloche-web`, `cloche-seq` |
| TrustGate | `sites/trustgate.caddy` | `trustgate_edge` | `{$TRUSTGATE_DOMAIN}` | `trustgate-zitadel`, `trustgate-zitadel-login` |
| Ledger | `sites/ledger.caddy` | `ledger_edge` | `{$LEDGER_DOMAIN}`, `app.` | `ledger-web` |
| Home | `sites/home.caddy` | — (host network) | `{$HOME_DOMAIN}` | `host.docker.internal:8123` |

Ledger is laid out like Cloche without logs: one nginx container, `web`, serves the SPA with its
`/api` proxy on every host name. Its compose file owes this proxy the external network
`ledger_edge`, created by its deploy script if missing, the alias `ledger-web` on `web`, and its
`api` on `ledger_edge` without an alias, only to resolve `${TRUSTGATE_DOMAIN}` to Caddy — Ledger
signs in through TrustGate, in an organization of its own (see [the issuer alias](#the-issuer-alias)).
Until that stack runs, Caddy answers `502` on Ledger's names; the certificates are issued as soon as
their DNS records point here.

Home is Home Assistant from `../SmartHome`. It runs with `network_mode: host` (device discovery,
Bluetooth over D-Bus), so it is on no Docker network: Caddy reaches it at `host.docker.internal:8123`,
a name `extra_hosts` maps to the Docker host gateway. Home Assistant has its own sign-in, so the site
has no `basic_auth`; its `configuration.yaml` trusts `X-Forwarded-For` from Docker's bridge range
(`172.16.0.0/12`), where Caddy's connections come from. Port 8123 is open on every host interface:
close it in the firewall, or the sign-in page is reachable without TLS. It is the one application
that keeps a published port: its `mosquitto` listens on 8883 (MQTT over TLS) for the ESP32 boards, a protocol
Caddy does not proxy. That listener uses the certificate Caddy issues for `HOME_DOMAIN`, copied out
of this project's `caddy` by SmartHome's `copy-certs.sh`; renaming or removing the site leaves the
broker with a certificate that is never renewed.

---

## 4. `.env`

| Variable | | |
|----------|--|--|
| `ACME_EMAIL` | required | The Let's Encrypt account address: expiry warnings and account notices go there |
| `CLOCHE_DOMAIN` | required | Cloche's registered domain. **Must equal `DOMAIN` in `deploy/.env`** — Cloche builds its URLs and CORS origins from that one, and Caddy serves this one |
| `LEDGER_DOMAIN` | required | Ledger's registered domain, `ledgercloud.bid`. Must equal the domain Ledger's own deploy is configured with |
| `TRUSTGATE_DOMAIN` | required | The identity service's domain, `trustgate.com.ua`: served by `sites/trustgate.caddy` and used as the issuer alias. **Must equal `TRUSTGATE_DOMAIN` in `trustgate/.env`** and the issuer every product is configured with (Cloche: `AUTH_DOMAIN` in `deploy/.env`). A mismatch shows as a certificate for the wrong name and products that cannot reach the issuer |
| `HOME_DOMAIN` | required | Home's host name, `home.trustgate.com.ua`. **Must equal `DOMAIN` in `SmartHome/.env`** — `copy-certs.sh` looks for the certificate under that name |

`chmod 600 .env`. It is gitignored like every other `.env`.

---

## 5. Adding another application

1. **DNS.** Point the A/AAAA records of every host name at this server, before the first start —
   otherwise Caddy retries the certificate with backoff until they exist.
2. **The application's compose file.** Declare the network as external and give each upstream an
   alias; publish no ports:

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

3. **`docker-compose.yml` here.** Add the network at the top level and to `caddy`, and pass the
   domain:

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

4. **`.env` and `.env.example`.** Add `OTHER_DOMAIN`.
5. **`sites/other.caddy`.**

   ```caddyfile
   {$OTHER_DOMAIN} {
   	import access_log
   	reverse_proxy other-web:80
   }
   ```

6. **`./scripts/up.sh`.** It creates `other_edge` if missing, recreates Caddy with the new network and
   reloads the configuration.

---

## 6. Operations

`scripts/up.sh` is the whole workflow, for the first start, a Caddyfile change and an image update
alike:

1. refuses to run without `.env`;
2. creates every external network from `docker-compose.yml` that does not exist;
3. `docker compose pull`;
4. `docker compose run --rm validate`;
5. `docker compose up -d --remove-orphans`, then `caddy reload`.

`validate` is a second service in `docker-compose.yml`, under the `tools` profile so `up` never
starts it: the pulled image, the same environment and the same `Caddyfile` and `sites/`, but no
network and no ports, running `caddy validate`. It runs **before** `up -d` because `up -d` recreates
Caddy whenever its environment or image changed, and a recreated Caddy that cannot load its
configuration restarts in a loop and takes every site on the server down with it. Validating inside
the running container would come too late for exactly the changes that hurt most: a new variable in
`.env`, such as a password where a hash belongs. A configuration that fails stops the script, and the
running Caddy keeps serving the old one.

The reload is needed because `Caddyfile` and `sites/` are bind mounts: compose does not see their
contents change, so `up -d` leaves a running Caddy alone. Reloading swaps the configuration without
a restart or dropped connections.

```bash
docker compose logs -f caddy                                                     # issuance, renewal, errors
docker compose run --rm validate
docker compose exec caddy caddy reload  --config /etc/caddy/Caddyfile
```

| Volume | Contents | If you lose it |
|--------|----------|----------------|
| `edge_caddy_data` | Every domain's certificates and the ACME account key | Caddy re-issues on the next start, but repeated loss hits Let's Encrypt's limit of 50 certificates per registered domain per week |
| `edge_caddy_config` | Caddy's autosaved config | Harmless |

**Updating Caddy.** `caddy:2-alpine` follows the latest 2.x; `./scripts/up.sh` pulls it and
recreates the container if the image changed.

---

## 7. Logs

Cloche's `vector` reads this Caddy's output from the Docker socket, matching it by the labels
`com.docker.compose.project=edge` and `com.docker.compose.service=caddy`. Access-log lines are kept
only when the request's host is Cloche's `DOMAIN` or one of its subdomains, so other applications'
traffic never enters Cloche's Seq. Caddy's other lines — certificate issuance, renewals, errors —
are shipped whole, for every domain. See Cloche's
[Logs](../../../deploy/docs/en/07-operations/index.md#4-logs).

Ledger and TrustGate have no log server of their own: their requests are in this Caddy's access
log, read with `docker compose logs caddy` here. Zitadel's own logs are read in `trustgate/` with
`docker compose logs zitadel`.

---

## 8. Moving from Caddy inside `deploy/`

Both Caddys want 80 and 443, so the old one must be gone before the new one starts:

```bash
cd deploy && ./scripts/deploy.sh   # creates cloche_edge, removes the orphaned caddy
cd ../edge && ./scripts/up.sh      # the shared Caddy takes over 80 and 443
docker volume rm cloche_caddy_data cloche_caddy_config
```

The sites are down between the two commands, and certificates are issued anew rather than carried
over — acceptable while Cloche is not launched.

---

## 9. Troubleshooting

| Symptom | Cause |
|---------|-------|
| `502 Bad Gateway` | The upstream is not on the application's `<app>_edge` network, or its alias differs from the one in `sites/<app>.caddy`. `docker network inspect cloche_edge` lists the members and their aliases |
| `network cloche_edge declared as external, but could not be found` | The network does not exist yet. `./scripts/up.sh` or the application's deploy script creates it |
| `port is already allocated` on 80/443 | Something else holds the ports — usually the old Caddy from `deploy/`; see §8 |
| A product's API cannot reach `TRUSTGATE_DOMAIN` from inside its container | The `${TRUSTGATE_DOMAIN}` alias is missing on Caddy's attachment to that product's network, or the calling service is not on it; see [the issuer alias](#the-issuer-alias) |
| `400 Bad Request` on Home, and Home Assistant logs `A request from a reverse proxy was received from …, but your HTTP integration is not set-up for reverse proxies` | Caddy's source address is outside `trusted_proxies` in `SmartHome/homeassistant/config/configuration.yaml` — Docker was given a different address pool. Add the address from the log and restart Home Assistant |
| `502 Bad Gateway` on Home | Home Assistant is not running or not listening on 8123 on the host, or the firewall drops traffic from the Docker bridge to the host |
