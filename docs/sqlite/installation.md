---
title: SQLite — installation och verktyg
description: "SQLite behöver ingen server. Det sitter inbyggt i Python, .NET och de flesta moderna plattformar — men rätt verktyg gör skillnad."
parent: SQLite
nav_order: 101
---

# Installation och verktyg

SQLite är inte en server du installerar, det är ett bibliotek som länkas in i din applikation. I de flesta fall behöver du inte installera något alls. Ja, det är dagens enklaste installation.

## Inbyggt stöd

| Miljö | Inbyggt |
|-------|---------|
| Python | ✅ `import sqlite3` — ingår i standardbiblioteket |
| .NET / C# | ✅ via `Microsoft.Data.Sqlite` (NuGet) |
| Node.js | ❌ installera `better-sqlite3` |
| Android / iOS | ✅ inbyggt i OS |
| Webbläsare | ✅ via `sql.js` (WebAssembly-port) |

## DB Browser for SQLite

Det enklaste sättet att utforska en SQLite-databas utan kod.

```
https://sqlitebrowser.org
```

- Öppna `.db`-filer direkt
- Kör SQL-queries interaktivt
- Bläddra i tabeller, skapa schema
- Exportera till CSV

**Installera:**
```bash
# Ubuntu / Debian
sudo apt install sqlitebrowser

# macOS
brew install --cask db-browser-for-sqlite
```

Windows: ladda ner installationsfilen från webbplatsen.

## SQLite CLI

Kommandoradsverktyget `sqlite3` följer ofta med OS:et.

```bash
# Kontrollera om det finns
sqlite3 --version

# Ubuntu / Debian
sudo apt install sqlite3

# macOS (ingår, eller via Homebrew)
brew install sqlite
```

### Grundläggande CLI-kommandon

```bash
# Öppna eller skapa en databas
sqlite3 myapp.db

# Inuti sqlite3-prompten:
.tables          -- lista alla tabeller
.schema          -- visa CREATE-satser
.mode column     -- snyggare kolumnformat
.headers on      -- visa kolumnnamn
.quit            -- avsluta
```

## Aktivera foreign keys

```sql
-- Körs i varje anslutning — annars ignoreras REFERENCES
PRAGMA foreign_keys = ON;
```

SQLite stänger av foreign key-kontroll som standard för bakåtkompatibilitet. Lägg alltid till denna rad direkt efter att du öppnat anslutningen.

## WAL-läge — bättre prestanda för flertrådig access

```sql
PRAGMA journal_mode = WAL;
```

WAL (Write-Ahead Logging) tillåter parallella läsningar under en skrivning. Rekommenderas för webbapplikationer och situationer med mer än en anslutning.

## Databas i minnet

```sql
-- Öppna en temporär databas som försvinner när anslutningen stängs
sqlite3 :memory:
```

Perfekt för testning och benchmarking.
