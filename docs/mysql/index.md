---
title: MySQL / MariaDB
description: "MySQL och MariaDB — installation, dialektskillnader, lagrade procedurer, triggers och vad som skiljer dem från standard SQL."
nav_order: 80
has_children: true
---

# MySQL / MariaDB

MySQL är världens mest använda open-source-databas. MariaDB är en fork som uppstod 2009 när Oracle köpte MySQL — API-kompatibel men med egna tillägg och en mer aktiv community.

I de flesta fall kan du använda samma SQL för båda, så du behöver inte välja sida idag. Skillnaderna noteras per sida.

## Kännetecken

- Standardmotorn är **InnoDB** (ACID, foreign keys, row-level locking)
- Äldre motorn **MyISAM** saknar transaktioner och foreign keys — undvik den
- `AUTO_INCREMENT` för auto-genererade ID:n
- Case-insensitive som standard på Windows, case-sensitive på Linux (beroende på filsystem)
- JSON-stöd sedan MySQL 5.7 / MariaDB 10.2

## Auto-increment

```sql
CREATE TABLE Produkt (
    id    INT AUTO_INCREMENT PRIMARY KEY,
    namn  VARCHAR(100) NOT NULL,
    pris  DECIMAL(10,2)
);
```

MariaDB stödjer också `GENERATED ALWAYS AS IDENTITY` sedan version 10.3 (ANSI-kompatibelt).

## Teckenkodning

Sätt alltid `utf8mb4` — MySQL:s `utf8` är begränsat till 3-byte-tecken och stödjer inte emojis.

```sql
CREATE DATABASE mydb
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;
```

## Verktyg

| Verktyg | Typ | Plattform |
|---------|-----|-----------|
| MySQL Workbench | GUI | Mac, Windows, Linux |
| DBeaver | GUI (stödjer alla databaser) | Mac, Windows, Linux |
| phpMyAdmin | Webb | Alla |
| MySQL CLI (`mysql`) | Terminal | Alla |

## Avsnitt

| Sida | Innehåll |
|------|---------|
| [Installation](installation/) | Docker, native, konfiguration |
| [Datatyper](../grunder/datatyper.md) | MySQL-specifika typer och skillnader |
| [Lagrade procedurer](stored-procedures/) | CREATE PROCEDURE, IN/OUT-parametrar |
| [Triggers](triggers/) | BEFORE/AFTER INSERT/UPDATE/DELETE |
| [Testa dig själv](testa-dig-sjalv/) | Övningar |
