# Seafile CE — single-file compose stack

A single-file Docker Compose stack for [Seafile Community Edition](https://www.seafile.com/),
consolidated from Seafile's official three-file layout
(`seafile-server.yml` + `caddy.yml` + `seadoc.yml`).

## What's in the stack

| Service   | Image                   | Role                           |
|-----------|-------------------------|--------------------------------|
| `db`      | `mariadb:10.11`         | Database (ccnet/seafile/seahub)|
| `redis`   | `redis:7-alpine`        | Cache                          |
| `seafile` | `seafileltd/seafile-mc` | Seafile server                 |

## What's not in the stack

- **SeaDoc** — disabled via `ENABLE_SEADOC=false`. The official `seadoc.yml`
  service is not included; run it as a separate stack if you want collaborative
  editing.
- **Reverse proxy / TLS** — the official layout ships a Caddy sidecar; this
  stack instead publishes plain HTTP on port 80 and is meant to sit behind a
  reverse proxy you run separately.

## Configuration

All secrets and deployment-specific values live in a `.env` file next to the
compose file — see [`env.template`](env.template) for the full list. Nothing
sensitive belongs in this repo; `.env` is gitignored.

Required variables are enforced at compose time (`${VAR:?...}`), so a missing
or empty value fails loudly instead of starting with a hole in the config.