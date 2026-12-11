# docker-kosync

[![validate](https://github.com/egoexpress/docker-kosync/actions/workflows/validate.yml/badge.svg)](https://github.com/egoexpress/docker-kosync/actions/workflows/validate.yml)

Docker Compose setup for the [KOReader sync server](https://github.com/koreader/koreader-sync-server),
served behind [nginx-proxy](https://github.com/nginx-proxy/nginx-proxy) with
automatic Let's Encrypt certificates from
[acme-companion](https://github.com/nginx-proxy/acme-companion).

The server keeps KOReader reading progress (which page, percentage, last
device) in sync between devices. It stores no book files and no file names —
only a 32-character hash per document plus the progress values.

## What this repository contains

| File                                  | Purpose                                                     |
| ------------------------------------- | ----------------------------------------------------------- |
| `docker-compose.yml`                  | The sync server and its persistent data volume               |
| `.env.example`                        | Template for hostname, certificate email and registration    |
| `.github/workflows/validate.yml`      | CI check that the Compose file renders                       |
| `renovate.json`                       | Automated updates, including the kosync digest               |

## Architecture

```
KOReader ──HTTPS──▶ nginx-proxy ──HTTP:17200──▶ kosync ──▶ /var/lib/redis
                        ▲
                        └── acme-companion (certificates)
```

The upstream image runs OpenResty with two listeners:

- `7200` — HTTPS with a self-signed certificate
- `17200` — plain HTTP, meant for a reverse proxy that terminates TLS

The stack points nginx-proxy at `17200` via `VIRTUAL_PORT`, so the self-signed
certificate never reaches a client. `VIRTUAL_HOST` and `LETSENCRYPT_HOST` make
nginx-proxy create the virtual host and acme-companion request a certificate.

Both proxy containers and this stack share the external Docker network
`proxy_frontend`.

## Requirements

- Docker with the Compose plugin
- A running nginx-proxy + acme-companion stack attached to `proxy_frontend`
- A DNS `A`/`AAAA` record for `VIRTUAL_HOST` pointing at the proxy host, ports
  80 and 443 reachable for the HTTP-01 challenge

## Configuration

| Variable                   | Example          | Notes                                                     |
| -------------------------- | ---------------- | --------------------------------------------------------- |
| `VIRTUAL_HOST`             | `kosync.example.com` | Domain nginx-proxy serves; must already resolve       |
| `LETSENCRYPT_EMAIL`        | `admin@example.com`  | Let's Encrypt contact address                          |
| `ENABLE_USER_REGISTRATION` | `true`           | Allow account creation through the API                    |

Set these in your stack environment or in a local `.env` copied from
`.env.example`; the values above are placeholders, not defaults.

`ENABLE_USER_REGISTRATION` is read at container start. Leave it `true` while
your devices register, then switch it to `false` and redeploy so the public API
can no longer create accounts. Registration is open to anyone who can reach the
host, and there is no invite mechanism.

## Deployment

This repository is meant to be run as a Portainer GitOps stack on any Docker
host that already runs nginx-proxy:

- Stack name, environment and host are yours to choose
- Repository `https://github.com/egoexpress/docker-kosync`, branch `main`,
  compose path `docker-compose.yml`
- Provide `VIRTUAL_HOST`, `LETSENCRYPT_EMAIL` and `ENABLE_USER_REGISTRATION` as
  stack environment variables
- For auto-update, enable the stack webhook and add a matching GitHub push hook
  in your fork

A push to `main` therefore redeploys the stack immediately. To run it by hand
instead:

```sh
git clone git@github.com:egoexpress/docker-kosync.git
cd docker-kosync
cp .env.example .env
$EDITOR .env        # set VIRTUAL_HOST and LETSENCRYPT_EMAIL
docker compose up -d
```

The external network has to exist before this stack starts:

```sh
docker network create proxy_frontend
```

Check that the server answers once the certificate is issued:

```sh
curl -H "Accept: application/vnd.koreader.v1+json" \
  https://$VIRTUAL_HOST/healthcheck
# {"state":"OK"}
```

## Using it from KOReader

1. On the reader: **Tools → Progress sync → Custom sync server** and enter the
   hostname from `VIRTUAL_HOST` as an `https://` URL (for example
   `https://kosync.example.com`).
2. Register a username and password (the same credentials on every device).
   KOReader hashes the password with MD5 locally; the server never sees it.
3. Open a book and let the plugin push progress. Repeat the setup on the other
   devices with the same account.

Accounts are per user; every user only sees their own progress.

### How documents are matched

KOReader derives the document key on the device, not from the path, so a book
may live at different locations and even carry different file names on each
device. The default method is *Binary*: a partial MD5 over 1 KiB samples at
offsets 256 B, 1 KiB, 4 KiB, 16 KiB, … up to 256 MiB, cached in the book's
`.sdr` settings. A copy of the same file always matches; a converted book
(EPUB ↔ KEPUB), a different edition, or a re-download with changed metadata
does not, even when the text is identical. Because only samples are read,
files need not be byte-identical in the strict sense, but everything in those
regions must match.

The alternative *Filename* method hashes only the bare file name (extension
included, case-sensitive, path ignored). It has to be selected on every
device, and switching methods changes the document key, so progress stored
under the other key is no longer found.

## Data and backups

Everything lives in the named volume `kosync_data`, mounted at
`/var/lib/redis`:

- Redis AOF and RDB files with accounts and reading progress

The separate `kosync_logs` volume keeps the Redis log; the application's own logs are in the
container's `docker logs`.

Redis runs with `appendonly yes`, so a plain restart loses nothing. For a
consistent copy, stop the container first:

```sh
docker compose stop app
docker run --rm -v kosync_data:/data -v "$PWD":/backup \
  alpine tar czf /backup/kosync-backup.tar.gz -C /data .
docker compose start app
```

Both volumes are prefixed with the compose project name (the stack name in
Portainer).

## Updating

Upstream tags releases (`v2.1.1`, …) and additionally pushes `latest` for every
master commit, whose image is newer than the last release. The stack runs

```
ghcr.io/koreader/kosync:latest@sha256:ac8758d7…
```

— the `latest` tag pinned to the digest that was current when this was written
(master commit `sha-46ef6b8`, 2026-09-23). The digest makes the running image
reproducible; `latest` alone would silently change on every redeploy.

Renovate watches that digest and opens a pull request when upstream moves
`latest`. Merging it and pushing to `main` redeploys the stack through the
webhook. To update by hand, take the current digest from the
[package page](https://github.com/koreader/koreader-sync-server/pkgs/container/kosync)
and replace the `@sha256:` part:

```sh
docker buildx imagetools inspect ghcr.io/koreader/kosync:latest | head -1
```

## Troubleshooting

- **`502 Bad Gateway`** — the proxy cannot reach the container. `VIRTUAL_PORT`
  must be `17200`; `7200` serves HTTPS with a self-signed certificate and
  answers a plain HTTP proxy request badly.
- **No certificate issued** — DNS for `VIRTUAL_HOST` must resolve to the proxy
  host before acme-companion can validate the HTTP-01 challenge.
- **`Could not find network named 'proxy_frontend'`** — the external network is
  missing; start the proxy stack first.
- **Container `(unhealthy)`** — the image healthcheck probes
  `https://127.0.0.1:7200/healthcheck`; see `docker compose logs app` for a
  startup error.
- **Registration rejected** — `ENABLE_USER_REGISTRATION` is `false`. Set it
  back to `true`, redeploy, register, and turn it off again.

## License

The deployment configuration in this repository is released under the MIT
License. The sync server itself is AGPL-3.0; the image is pulled from GHCR and
not rebuilt here.
