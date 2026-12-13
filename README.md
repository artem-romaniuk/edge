# Edge

The shared reverse proxy for every application on this server. One Caddy owns ports 80, 443 and
443/udp, issues and renews TLS certificates for every domain, and routes each host name to its
application over a Docker network that application provides. The applications themselves publish
no ports, so releasing or stopping one never takes another one's site offline.

```bash
cd edge
cp .env.example .env && chmod 600 .env   # ACME_EMAIL and each application's domain
./scripts/up.sh
```

| File | What it is |
|------|------------|
| `docker-compose.yml` | The `caddy` service, its volumes, one external network per application, and `validate` |
| `Caddyfile` | The global block, the `(access_log)` snippet and `import sites/*.caddy` |
| `sites/cloche.caddy` | Cloche's host names and routes |
| `sites/ledger.caddy` | Ledger's host names (`ledgercloud.bid`, `app.`) and routes |
| `sites/trustgate.caddy` | TrustGate's host name (`trustgate.com.ua`): the shared Zitadel and its Login UI |
| `sites/home.caddy` | Home's host name (`home.trustgate.com.ua`): SmartHome's Home Assistant, on the host network |
| `.env.example` | `ACME_EMAIL` and each application's domain (`*_DOMAIN`) |
| `scripts/up.sh` | Creates missing networks, pulls, validates, then starts and reloads Caddy |

## What runs

```
                         :80 / :443 / :443-udp
                                  │
                           caddy (project edge) ── TLS (Let's Encrypt), HTTP→HTTPS
                                  │
          ┌───────────────────────┼──────────────────────┬───────────────┐
     cloche_edge            trustgate_edge             ledger_edge     host-gateway
          │                       │                      │               │
 cloche-web · cloche-seq   trustgate-zitadel          ledger-web     homeassistant
                           trustgate-zitadel-login                   (host :8123)

 One external network per application. Cloche's api and billing, and Ledger's api, resolve
 <TRUSTGATE_DOMAIN> to caddy through a network alias on their own network. Home Assistant runs on
 the host network and is reached as host.docker.internal.
```

## Documentation

English and Ukrainian, identical structure: **[`docs/en/index.md`](docs/en/index.md)** ·
**[`docs/uk/index.md`](docs/uk/index.md)**. The source tree carries no explanatory comments; every
rationale lives there. Cloche's own routes (`app.`, `logs.`) are described in
[`deploy/docs/en/04-edge/index.md`](../deploy/docs/en/04-edge/index.md); TrustGate's identity service
in [`trustgate/docs/en/index.md`](../trustgate/docs/en/index.md).
