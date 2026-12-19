---
title: SQL
description: "Det här är inte en kurs. Det är ett uppslagsverk om SQL och relationsdatabaser — med djupgående jämförelser mellan MySQL, PostgreSQL, SQLite och SQL Server."
layout: home
nav_order: 1
has_children: true
---

# SQL av Marcus A.M.

{: .important }
**Det här är inte en kurs.** Det är ett uppslagsverk. Du förväntas inte läsa det från början till slut — du använder det när du kör fast, när du glömt syntaxen, eller när du undrar vad som skiljer MySQL från PostgreSQL.

Hitta det du söker, förstå det, gå tillbaka till databasen. Och glömt syntaxen har vi alla gjort, det är därför du och den här boken är här.

---

## Hur boken är uppbyggd

SQL-syntaxen är nästan identisk mellan databaserna — men inte helt. Den här boken visar alltid **standard SQL** först (den dialektneutrala varianten som liknar ANSI SQL), och markerar sedan vad som skiljer sig åt i varje dialekt.

```
Standard SQL   →  grunden, fungerar som en "pseudokod" för konceptet
MySQL          →  vad som gäller specifikt för MySQL/MariaDB
PostgreSQL     →  vad Postgres gör annorlunda (och varför)
SQLite         →  begränsningarna och de smarta genvägar
SQL Server     →  T-SQL och Microsofts egenheter
```

---

## Vad hittar du här?

| Avsnitt | Innehåll |
|---------|---------|
| [Grunder](grunder/) | Relationsdatabaser, tabeller, nycklar, datatyper, verktyg |
| [SQL-kommandon](sql-kommandon/) | Steg för steg med övningar: SELECT, WHERE, JOIN, INSERT, UPDATE, DELETE |
| [SQL](sql/) | SELECT, INSERT, UPDATE, DELETE, joins, aggregation — dialektneutralt |
| [Normalisering](normalisering/) | 1NF, 2NF, 3NF och när du medvetet bryter mot dem |
| [Design](design/) | ER-diagram, relationer, junction-tabeller |
| [Säkerhet](sakerhet/) | SQL injection, användare, roller och rättigheter |
| [MySQL](mysql/) | MySQL/MariaDB — installation, dialekt, stored procedures, triggers |
| [PostgreSQL](postgresql/) | PostgreSQL — window functions, CTE, JSONB, extensions |
| [SQLite](sqlite/) | SQLite — inbyggt, lätt, och förvånansvärt kapabelt |
| [SQL Server](sqlserver/) | T-SQL — Microsoft-dialekten, Azure SQL |
| [Scenarios](scenarios/) | Konkreta problem och hur du löser dem |
| [Ordlista](grunder/ordlista.md) | Alla termer samlade för snabbslagning |

Använd sökfunktionen (överst till höger) eller menyn till vänster. Vet du inte vad det du söker heter? Börja i ordlistan.

---

## Om boken

Boken skapades för att ge studerande och yrkesverksamma ett ställe att gå tillbaka till — när man glömt hur en JOIN fungerar, när man undrar varför PostgreSQL hanterar NULL annorlunda, eller när man behöver förstå skillnaden mellan `LIMIT` och `TOP`.

Den uppdateras löpande och täcker de fyra vanligaste databaserna inom yrkeshögskola och industri: MySQL/MariaDB, PostgreSQL, SQLite och SQL Server.

/Marcus
