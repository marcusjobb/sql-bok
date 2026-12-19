---
title: PostgreSQL
description: "PostgreSQL — den mest standardkompatibla och funktionsrika open-source-databasen. Window functions, CTE, JSONB, extensions och mycket mer."
nav_order: 90
has_children: true
---

# PostgreSQL

PostgreSQL (ofta kallad "Postgres") är känd för att följa SQL-standarden strikt och erbjuda avancerade funktioner som saknas i MySQL. Den är förstahandsvalet när du behöver komplexare queries eller starka konsistensgarantier.

## Kännetecken

- Strikt SQL-standard — queries som fungerar i PostgreSQL är ofta portabla
- `SERIAL` eller `GENERATED ALWAYS AS IDENTITY` för auto-ID
- Inbyggd `UUID`-typ
- `JSONB` — binärt indexerat JSON, snabbare att söka i än vanlig `JSON`
- Window functions (`OVER`, `PARTITION BY`, `RANK`, `LAG`, `LEAD`)
- Common Table Expressions (WITH ... AS)
- Starka extensions: `pg_trgm` (fuzzy search), `PostGIS` (geodata), `pgvector` (vektorer för AI)
- Case-sensitive kolumnnamn — `"Namn"` och `"namn"` är olika

## Auto-increment

```sql
-- Gammal stil (fortfarande vanlig)
CREATE TABLE Produkt (
    id   SERIAL PRIMARY KEY,
    namn TEXT NOT NULL
);

-- Modern ANSI-standard (PostgreSQL 10+)
CREATE TABLE Produkt (
    id   INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    namn TEXT NOT NULL
);
```

## Citattecken

En lurig sak som biter de flesta minst en gång: PostgreSQL skiljer på enkla och dubbla citattecken.
- `'text'` — strängvärde
- `"KolumnNamn"` — identifierare (kolumn- eller tabellnamn)

```sql
-- Fel
SELECT "alice"   -- letar efter en kolumn som heter alice

-- Rätt
SELECT 'alice'   -- strängen alice
```

MySQL är mer permissivt och tillåter ibland dubbla citattecken för strängar. Skriv aldrig kod som förlitar sig på det.

## Verktyg

| Verktyg | Typ | Plattform |
|---------|-----|-----------|
| pgAdmin | GUI | Mac, Windows, Linux |
| DBeaver | GUI | Mac, Windows, Linux |
| psql | Terminal | Alla |
| TablePlus | GUI | Mac, Windows |

## Avsnitt

| Sida | Innehåll |
|------|---------|
| [Installation](installation/) | Docker, pg_hba.conf, psql |
| [Datatyper](../grunder/datatyper.md) | UUID, JSONB, arrays, tsvector |
| [Window functions](window-functions/) | OVER, PARTITION BY, RANK, LAG, LEAD |
| [CTE](cte/) | WITH ... AS — common table expressions |
| [Extensions](extensions/) | pg_trgm, PostGIS, pgcrypto |
| [Testa dig själv](testa-dig-sjalv/) | Övningar |
