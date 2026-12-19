---
title: SQLite
description: "SQLite — en komplett SQL-databas i en enda fil. Inbyggt i Python, Android, iOS och hundratals andra miljöer. Enkel, portabel och förvånansvärt kapabel."
nav_order: 100
has_children: true
---

# SQLite

SQLite är inte en server — det är ett bibliotek. Hela databasen är en enda fil. Det finns ingen server att konfigurera, inga anslutningar att hantera, ingen autentisering.

Det låter begränsat, men SQLite är förmodligen den mest använda databasen i världen — den sitter inbyggd i varje Android-telefon, varje iPhone, varje webbläsare, Python, och hundratals applikationer.

En databas som får plats i en fil. Hur coolt är inte det?

## Kännetecken

- En fil = en databas (t.ex. `myapp.db`)
- Ingen server, inga anslutningspool, ingen konfiguration
- Inbyggt i Python (`sqlite3`), .NET (`Microsoft.Data.Sqlite`), Node.js (`better-sqlite3`)
- **Dynamic typing** — kolumners datatyp är en rekommendation, inte ett krav
- Begränsat ALTER TABLE — kan inte ändra eller ta bort kolumner (förrän 3.35.0)
- Foreign keys inaktiverade som standard
- Inga stored procedures
- Inga users/roles

## Dynamic typing — SQLites största särdrag

SQLite lagrar värden i fem **storage classes**:

| Storage class | Vad som lagras |
|--------------|---------------|
| `NULL` | NULL-värde |
| `INTEGER` | Heltal (1–8 bytes) |
| `REAL` | 8-byte flytpunkt |
| `TEXT` | UTF-8 / UTF-16-sträng |
| `BLOB` | Rådata, as-is |

Kolumntypen är "type affinity" — en preferens, inte ett krav. Du kan sätta in `'hej'` i en `INTEGER`-kolumn och SQLite accepterar det.

```sql
CREATE TABLE Test (id INTEGER, värde TEXT);
INSERT INTO Test VALUES (1, 42);      -- 42 lagras som INTEGER trots TEXT-kolumn
INSERT INTO Test VALUES ('två', 'x'); -- 'två' lagras som TEXT i INTEGER-kolumn
```

Det gör SQLite permissivt — men det kan ge oväntade resultat om du inte är medveten om det.

## Foreign keys — aktivera manuellt

```sql
-- Körs i varje anslutning
PRAGMA foreign_keys = ON;
```

Utan detta ignoreras alla `REFERENCES`-definitioner och ON DELETE CASCADE fungerar inte.

## Verktyg

| Verktyg | Typ | Plattform |
|---------|-----|-----------|
| DB Browser for SQLite | GUI | Mac, Windows, Linux |
| DBeaver | GUI | Mac, Windows, Linux |
| sqlite3 CLI | Terminal | Alla |
| SQLiteOnline.com | Webb | Alla |

## Avsnitt

| Sida | Innehåll |
|------|---------|
| [Installation](installation/) | Inbyggt, DB Browser, CLI |
| [Datatyper](../grunder/datatyper.md) | Storage classes, type affinity |
| [Begränsningar](../grunder/constraints.md) | Vad SQLite inte stödjer (och workarounds) |
| [Testa dig själv](testa-dig-sjalv/) | Övningar |
