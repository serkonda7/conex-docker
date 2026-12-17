# conex-docker
Docker deployment for [conex](https://github.com/serkonda7/conex).


## Updating
```sh
# Optional: pin a release, see Version
CONEX_VERSION=stable
sed -i "s/^#\?CONEX_VERSION=.*/CONEX_VERSION=$CONEX_VERSION/" .env

# Backup data
docker compose exec -T postgres pg_dump -U conex -Fc conex > backups/conex-$(date +%F).dump
docker compose exec -T conex tar czf - -C /opt/conex/data . > backups/conex-data-$(date +%F).tar.gz

# Update and restart
git pull
docker compose pull          # stable or release tag
docker compose up -d         # add --build for main or another branch

# Optional: Cleanup space (unused images, build cache)
docker image prune -f
docker builder prune -f
```


### Rollback
```sh
# Set previous release
CONEX_VERSION=1.1.0
BACKUP_DATE=2026-10-01

# Pull
docker compose stop conex
sed -i "s/^#\?CONEX_VERSION=.*/CONEX_VERSION=$CONEX_VERSION/" .env
docker compose pull

# Restore
docker compose exec -T postgres pg_restore -U conex -d conex --clean --if-exists < backups/conex-$BACKUP_DATE.dump
docker compose run --rm --no-deps -v "$PWD/backups:/backup:ro" --entrypoint sh conex \
  -c "find /opt/conex/data -mindepth 1 -delete && tar xzf /backup/conex-data-$BACKUP_DATE.tar.gz -C /opt/conex/data"

# Restart
docker compose up -d
```


### Postgres 17 to 18
Postgres 18 uses a new volume (`conex-postgres18-data`), the old one stays
untouched. Migrate once with dump and restore:

```sh
DUMP=backups/conex-pre-pg18-$(date +%F).dump

# Dump from Postgres 17
docker compose stop conex conex-web
docker compose exec -T postgres pg_dump -U conex -Fc conex > $DUMP

# Start Postgres 18 on the new volume and restore
git pull
docker compose up -d --wait postgres
docker compose exec -T postgres pg_restore -U conex -d conex --no-owner < $DUMP

# Restart
docker compose up -d
```

Rollback: `git checkout` the previous commit and `docker compose up -d`,
the Postgres 17 volume still holds the old data. Once Postgres 18 runs fine,
remove it with `docker volume rm <project>_conex-postgres-data`.


## Services
```mermaid
flowchart LR
  client([Browser])
  agfeo([AGFEO Dashboard])
  subgraph host [Host]
    subgraph compose [Docker Compose]
      web[conex-web]
      ldap[agfeo-ldap]
      conex[conex]
      postgres[(postgres)]
    end
    opencode([opencode serve])
  end
  client -- "80/443" --> web
  agfeo -. "389/636" .-> ldap
  web -- "/api/*" --> conex
  ldap -.-> conex
  conex --> postgres
  conex -. AI .-> opencode
```

| Service      | Contents                                                   | Port    | Volume                            |
| ------------ | ---------------------------------------------------------- | ------- | --------------------------------- |
| `conex`      | bun API server                                             | 3000    | `conex-data` at `/opt/conex/data` |
| `conex-web`  | Caddy serving the UI over HTTPS, proxying `/api/*`         | 80, 443 | `conex-web-data`, certificates    |
| `postgres`   | `postgres:18-alpine`, the conex database                   | 5432    | `conex-postgres18-data`           |
| `agfeo-ldap` | Optional, see [AGFEO Dashboard](#agfeo-dashboard-optional) | 1389    | -                                 |

The [AI integration](#ai-optional) uses an `opencode serve` running on the host, outside of compose.


## Quickstart
```sh
git clone https://github.com/serkonda7/conex-docker conex-docker
cd conex-docker
cp docker-compose.override.yml.example docker-compose.override.yml
sed "s/^POSTGRES_PASSWORD=.*/POSTGRES_PASSWORD=$(openssl rand -hex 24)/" .env.example > .env
sed "s/^appKey = .*/appKey = \"$(openssl rand -hex 48)\"/" config.toml.example > config.toml
docker compose up -d
```

Open <https://localhost> and create the admin account. For the certificate
warning, see [HTTPS](#https).


## Configuration
- `.env`: compose settings, from `.env.example`.
  - `POSTGRES_PASSWORD` only takes effect when the database volume is created.
- `config.toml`: server config, from `config.toml.example`. Needs an `appKey`
  of 32+ characters.


### Version
`CONEX_VERSION` in `.env` selects the conex version and is also the image tag:

- `stable` (default): latest release
- a release tag, e.g. `1.1.0`
- `main`: the `main` branch
- any other branch, e.g. `feat-foobar`

Releases (`stable` and tags) are prebuilt by conex CI and published to
`ghcr.io/serkonda7/conex{,-web,-agfeo-ldap}`, get them with `docker compose pull`.

Branches are built locally from the conex repository with
`docker compose up -d --build`. The value must be a valid docker tag.


### HTTPS
Caddy redirects port 80 to 443 and picks the certificate by `CONEX_HOST`:

- public domain: Let's Encrypt (DNS and ports 80/443 must reach the host)
- `localhost`, IP, `*.local`, `*.internal`, `*.home.arpa`: Caddy's local CA

```sh
sed -i 's/^CONEX_HOST=.*/CONEX_HOST=conex.example.com/' .env
echo 'CONEX_TLS=internal' >> .env   # optional: local CA for a public domain too
docker compose up -d
```

Export the local CA's root certificate and trust it on the clients:

```sh
docker compose cp conex-web:/data/caddy/pki/authorities/local/root.crt conex-root.crt
```

Login needs HTTPS (`Secure` cookies). Behind another reverse proxy, forward
to `conex-web:443`.


### AGFEO Dashboard (optional)
LDAP contact directory for the AGFEO Dashboard, on host port 389:

```sh
echo 'COMPOSE_PROFILES=agfeo-ldap' >> .env
docker compose pull agfeo-ldap   # or `up -d --build` for a branch
docker compose up -d
```

LDAPS (plain LDAP sends passwords unencrypted): put `cert.pem` and `key.pem`
into `certs/` (readable by uid 1000), uncomment the `volumes` of `agfeo-ldap` in
`docker-compose.override.yml` and change its port to `636:1389`, then:

```sh
printf '%s\n' AGFEO_LDAP_TLS_CERT=/etc/agfeo-ldap/cert.pem AGFEO_LDAP_TLS_KEY=/etc/agfeo-ldap/key.pem >> .env
docker compose up -d
```

conex user and Dashboard setup, see [conex docs](https://github.com/serkonda7/conex/blob/main/docs/src/integrations/agfeo.md).


### AI (optional)
AI updates of device types and manufacturers use the free OpenCode Zen models
through an `opencode serve` instance. Run it on the host, logged in to OpenCode,
listening on the Docker bridge (not only `127.0.0.1`):

```sh
OPENCODE_SERVER_PASSWORD=$(openssl rand -hex 24)
echo "OPENCODE_SERVER_PASSWORD=$OPENCODE_SERVER_PASSWORD" >> .env
OPENCODE_SERVER_PASSWORD=$OPENCODE_SERVER_PASSWORD opencode serve --hostname 0.0.0.0 --port 4096
```

Keep port 4096 firewalled from outside. Then enable it in `config.toml`:

```toml
[ai.opencode]
url = "http://host.docker.internal:4096"
```

`docker compose up -d`, then pick a default model under Administration →
Global settings. Details, see [conex docs](https://github.com/serkonda7/conex/blob/main/docs/src/integrations/ai.md).
