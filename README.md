# postgis-vector-node

postgresql,postgis docker container with pgvector, node and pnpm added

[![Build Status](https://github.com/AlessioGr/postgis-vector-node/actions/workflows/build.yml/badge.svg)](https://github.com/AlessioGr/postgis-vector-node/actions)

```bash
podman pull ghcr.io/alessiogr/postgis-vector-node:latest
```

## What's inside

Built on top of [`ghcr.io/payloadcms/postgis-vector:latest`](https://github.com/payloadcms/postgis-vector) (see its README for the bundled Postgres extensions), with Node and pnpm added:

| Component  | Version | Source                                                                      |
| ---------- | ------- | --------------------------------------------------------------------------- |
| PostgreSQL | 17.12   | `postgis-vector` base image                                                 |
| PostGIS    | 3.7.0   | `postgis-vector` base image                                                 |
| pgvector   | 1.0.0   | `postgis-vector` base image                                                 |
| Node.js    | 24.24.0 | `NODE_VERSION` in the [Dockerfile](./Dockerfile)                            |
| pnpm       | 11.29.0 | `PNPM_VERSION` in the [Dockerfile](./Dockerfile)                            |

Images are published for `linux/amd64` and `linux/arm64`. Like the base image, no Postgres extensions are created on init: create the ones you need with `CREATE EXTENSION` (or let your app do it).

## Build

```sh
podman build -t postgis-vector-node .
```

## Minimal Run

```sh
podman run -it --name postgis-vector-node -e POSTGRES_PASSWORD=mysecretpassword -d postgis-vector-node
podman exec -it postgis-vector-node bash

$ node --version && pnpm --version
$ su - postgres -c "psql -c 'select name, default_version from pg_available_extensions order by name;'"
```
