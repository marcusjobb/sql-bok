---
title: SQL
description: "SELECT, INSERT, UPDATE, DELETE — den dialektneutrala grunden. Varje sida visar standard SQL och markerar sedan vad som skiljer sig i MySQL, PostgreSQL, SQLite och SQL Server."
nav_order: 20
has_children: true
---

# SQL

Fyra databaser, ett språk med lite olika dialekter. Ungefär som svenskan i Göteborg och Skåne, man förstår varandra för det mesta.

Det här avsnittet täcker SQL-kärnan — de satser och konstruktioner som finns i alla fyra databaserna. Varje sida börjar med **standard SQL** (närmast ANSI-standarden) och markerar sedan dialektskillnader tydligt.

```
Standard SQL = konceptet och grundsyntaxen
Dialekter    = variationer, tillägg och begränsningar per databas
```

| Sida | Innehåll |
|------|---------|
| [CRUD](crud/) | SELECT, INSERT, UPDATE, DELETE |
| [Joins](joins/) | INNER, LEFT, RIGHT, FULL OUTER, CROSS, SELF |
| [Aggregation](aggregation/) | COUNT, SUM, AVG, MIN, MAX, GROUP BY, HAVING |
| [Beräkningar](berakningar/) | Aritmetik, strängfunktioner, datumberäkningar, CASE, COALESCE |
| [Underfrågor](underfragor/) | Subqueries, correlated subqueries, EXISTS |
| [Vyer](vyer/) | CREATE VIEW, uppdateringsbara vyer |
| [Index](index-sidor/) | CREATE INDEX, sammansatta index, när index hjälper |
| [Transaktioner](transaktioner/) | ACID, BEGIN, COMMIT, ROLLBACK, SAVEPOINT |
| [Begränsningar](begransningar/) | NOT NULL, UNIQUE, CHECK, DEFAULT, FOREIGN KEY |
| [Testa dig själv](testa-dig-sjalv/) | Övningsfrågor som täcker hela avsnittet |
