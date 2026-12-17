---
title: PostgreSQL — installation och verktyg
description: "PostgreSQL via Docker, native-installation, pg_hba.conf och psql-grunderna."
parent: PostgreSQL
nav_order: 91
---

# Installation och verktyg

Vi börjar lätt med att få igång Postgres. Elefanten i loggan är snällare än den ser ut.

## Docker — rekommenderat för utveckling

```bash
docker run --name postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=mydb \
  -p 5432:5432 \
  -d postgres:16
```

### docker-compose.yml

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: mydb
      POSTGRES_USER: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

## Anslut med psql inuti containern

```bash
docker exec -it postgres psql -U postgres -d mydb
```

## Lokal installation

**Ubuntu / Debian:**
```bash
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql

# Skapa en användare och databas
sudo -u postgres psql
CREATE USER myuser WITH PASSWORD 'mypassword';
CREATE DATABASE mydb OWNER myuser;
\q
```

**macOS:**
```bash
brew install postgresql@16
brew services start postgresql@16

# Eller använd Postgres.app — enklaste sättet på Mac
# https://postgresapp.com
```

**Windows:** ladda ner från [postgresql.org](https://www.postgresql.org/download/windows/) — inkluderar pgAdmin.

## psql — kommandoraden

```bash
# Anslut
psql -h localhost -U postgres -d mydb

# Inuti psql:
\l          -- lista databaser
\dt         -- lista tabeller i aktuell databas
\d tabell   -- visa schemadefinition för en tabell
\c mydb     -- byt databas
\timing     -- visa exekveringstid per query
\q          -- avsluta
```

## pg_hba.conf — autentisering

`pg_hba.conf` styr hur klienter autentiserar mot servern. Standard är `peer`-autentisering för lokala anslutningar (Linux) — din OS-användare måste matcha PostgreSQL-användaren.

För dev-ändamål är det enklast att ändra till `md5` eller `scram-sha-256`:

```
# pg_hba.conf — ändra "peer" till "md5" för lokal anslutning
local   all   all   md5
```

Starta om efter ändringar: `sudo systemctl restart postgresql`

{: .note }
Docker-imagen konfigurerar `md5`/`scram-sha-256` som standard — du behöver inte röra `pg_hba.conf` i Docker.

## Verktyg

| Verktyg | Typ | Plattform |
|---------|-----|-----------|
| pgAdmin 4 | GUI | Mac, Windows, Linux |
| DBeaver | GUI (multi-databas) | Mac, Windows, Linux |
| TablePlus | GUI | Mac, Windows |
| Postico | GUI | Mac |
| psql | Terminal | Alla |

### pgAdmin

```
https://www.pgadmin.org
```

Officiellt web-baserat GUI — kraftfullt men tungt. Ingår i Windows-installationspaketet.

## Anslutningssträng (.NET)

```
Host=localhost;Port=5432;Database=mydb;Username=postgres;Password=postgres;
```

## Versioner

PostgreSQL har en ny major-version varje år. Major-versioner stöds i 5 år. Välj alltid den senaste stabila (nu PostgreSQL 17) för nya projekt — äldre versioner saknar funktioner som denna bok beskriver.

| Version | Nyckelfeatures |
|---------|---------------|
| 17 (2024) | Merge join-förbättringar, COPY TO med WHERE |
| 16 (2023) | Parallell bulk-loading, `pg_stat_io` |
| 15 (2022) | MERGE-sats, förbättrad JSON |
| 14 (2021) | Multirange-typer, förbättrad connection pooling |
