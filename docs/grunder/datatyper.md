---
title: Datatyper
description: "TEXT, INTEGER, DATE — och vad varje databas faktiskt kallar dem. En praktisk jämförelse mellan MySQL, PostgreSQL, SQLite och SQL Server."
parent: Grunder
nav_order: 12
---

# Datatyper

Varje kolumn i en databas har en datatyp — den bestämmer vad som kan lagras och hur mycket utrymme det tar. Typsystemet skiljer sig märkbart mellan databaserna.

Vilken låda ska grejerna ligga i? Ett tal, en text eller ett datum? Det är frågan du svarar på varje gång du skapar en kolumn.

## Heltal

| Typ | MySQL | PostgreSQL | SQLite | SQL Server |
|-----|-------|-----------|--------|-----------|
| Litet heltal | `TINYINT` (1 byte) | `SMALLINT` | `INTEGER` | `TINYINT` |
| Vanligt heltal | `INT` | `INTEGER` | `INTEGER` | `INT` |
| Stort heltal | `BIGINT` | `BIGINT` | `INTEGER` | `BIGINT` |
| Auto-increment | `AUTO_INCREMENT` | `SERIAL` / `GENERATED ALWAYS AS IDENTITY` | `AUTOINCREMENT` | `IDENTITY(1,1)` |

SQLite är speciellt — den har bara en intern heltaltyp (`INTEGER`) och lagrar 1–8 bytes beroende på värdet. `TINYINT`, `BIGINT` m.fl. accepteras som namn men tolkas alla som `INTEGER`.

## Decimaltal

| Typ | MySQL | PostgreSQL | SQLite | SQL Server |
|-----|-------|-----------|--------|-----------|
| Exakt decimal | `DECIMAL(p,s)` | `NUMERIC(p,s)` | `REAL` | `DECIMAL(p,s)` |
| Flytpunkt | `FLOAT` / `DOUBLE` | `REAL` / `DOUBLE PRECISION` | `REAL` | `FLOAT` / `REAL` |

{: .warning }
Tänk på att `FLOAT` och `DOUBLE` **inte är exakta**, de avrundas binärt. Lagra aldrig pengar som float, för någon kommer att räkna ören. Använd `DECIMAL(10,2)` för belopp.

## Text

| Typ | MySQL | PostgreSQL | SQLite | SQL Server |
|-----|-------|-----------|--------|-----------|
| Fast längd | `CHAR(n)` | `CHAR(n)` | `TEXT` | `CHAR(n)` |
| Variabel längd | `VARCHAR(n)` | `VARCHAR(n)` | `TEXT` | `VARCHAR(n)` / `NVARCHAR(n)` |
| Obegränsad text | `TEXT` / `LONGTEXT` | `TEXT` | `TEXT` | `TEXT` / `NVARCHAR(MAX)` |

SQL Server har `NVARCHAR` för Unicode-text (UTF-16). I MySQL/PostgreSQL/SQLite är text alltid Unicode.

{: .note }
I PostgreSQL finns ingen prestandaskillnad mellan `CHAR(n)`, `VARCHAR(n)` och `TEXT`. Välj `TEXT` om du inte behöver längdbegränsning.

## Datum och tid

| Typ | MySQL | PostgreSQL | SQLite | SQL Server |
|-----|-------|-----------|--------|-----------|
| Datum | `DATE` | `DATE` | `TEXT` / `INTEGER` | `DATE` |
| Tid | `TIME` | `TIME` | `TEXT` | `TIME` |
| Datum + tid | `DATETIME` / `TIMESTAMP` | `TIMESTAMP` | `TEXT` / `INTEGER` | `DATETIME` / `DATETIME2` |
| Med tidszon | `TIMESTAMP` (ingen tz) | `TIMESTAMPTZ` | — | `DATETIMEOFFSET` |

SQLite har ingen inbyggd datumtyp. Det rekommenderade sättet är att lagra datum som `TEXT` i ISO 8601-format (`'2024-03-15'`) eller som `INTEGER` (Unix-tid) — och använda inbyggda datumfunktioner för beräkningar.

## Boolesk

| MySQL | PostgreSQL | SQLite | SQL Server |
|-------|-----------|--------|-----------|
| `TINYINT(1)` (0/1) | `BOOLEAN` (`true`/`false`) | `INTEGER` (0/1) | `BIT` (0/1) |

Varken MySQL eller SQL Server har en riktig boolesk typ. `TINYINT(1)` och `BIT` är konventioner.

## JSON

| MySQL | PostgreSQL | SQLite | SQL Server |
|-------|-----------|--------|-----------|
| `JSON` (sedan 5.7) | `JSON` / `JSONB` | `TEXT` | `NVARCHAR(MAX)` + `ISJSON()` |

PostgreSQL:s `JSONB` är binärt indexerat JSON — snabbare att söka i än vanlig `JSON`. Om du ska göra många queries mot JSON-data i Postgres, välj `JSONB`.

## UUID / GUID

| MySQL | PostgreSQL | SQLite | SQL Server |
|-------|-----------|--------|-----------|
| `CHAR(36)` (konvention) | `UUID` | `TEXT` | `UNIQUEIDENTIFIER` |

PostgreSQL har en inbyggd `UUID`-typ och funktionen `gen_random_uuid()`. SQL Server har `NEWID()` och `NEWSEQUENTIALID()`.
