---
title: Aggregation
description: "COUNT, SUM, AVG, MIN, MAX, GROUP BY och HAVING — sammanställa och gruppera data i SQL."
parent: SQL
nav_order: 60
---

# Aggregation

Aggregatfunktioner räknar ut ett värde för en grupp rader — inte rad för rad.

---

"Hur många?" och "hur mycket totalt?". Det är frågorna vi svarar på här.

## Grundläggande aggregatfunktioner

```sql
SELECT COUNT(*)          AS antal_rader,
       COUNT(pris)       AS antal_med_pris,   -- räknar inte NULL
       SUM(pris)         AS totalt,
       AVG(pris)         AS snitt,
       MIN(pris)         AS billigast,
       MAX(pris)         AS dyrast
FROM   Produkt;
```

`COUNT(*)` räknar alla rader. `COUNT(kolumn)` räknar rader där kolumnen inte är `NULL`.

**Alla fyra databaserna** stödjer dessa funktioner med identisk syntax.

---

## GROUP BY

Dela upp resultatet i grupper — en rad per grupp.

```sql
SELECT   kategori,
         COUNT(*)   AS antal,
         AVG(pris)  AS snittpriser
FROM     Produkt
GROUP BY kategori
ORDER BY snittpriser DESC;
```

Tänk på att varje kolumn i `SELECT` som inte är en aggregatfunktion måste finnas i `GROUP BY`.

```sql
-- Fel — namn är inte i GROUP BY och inte aggregerat
SELECT kategori, namn, COUNT(*)
FROM   Produkt
GROUP BY kategori;
```

{: .note }
MySQL tillåter ovanstående i äldre versioner (och returnerar ett godtyckligt `namn`). PostgreSQL, SQLite och SQL Server ger ett fel. Lita inte på MySQL:s permissiva beteende.

---

## HAVING

Filtrera grupper — som `WHERE`, men efter aggregering.

```sql
SELECT   kategori,
         COUNT(*)  AS antal
FROM     Produkt
GROUP BY kategori
HAVING   COUNT(*) > 5;   -- visa bara kategorier med mer än 5 produkter
```

| `WHERE` | `HAVING` |
|---------|---------|
| Filtrerar **rader** innan gruppering | Filtrerar **grupper** efter aggregering |
| Kan inte referera aggregatfunktioner | Kan referera aggregatfunktioner |

---

## Alias i HAVING och ORDER BY

Kan du använda ett alias från `SELECT` i `HAVING` eller `ORDER BY`?

| Databas | Alias i ORDER BY | Alias i HAVING |
|---------|-----------------|----------------|
| **MySQL** | ✅ | ✅ (tillägg) |
| **PostgreSQL** | ✅ | ❌ |
| **SQLite** | ✅ | ✅ |
| **SQL Server** | ✅ | ❌ |

```sql
-- Fungerar i MySQL och SQLite — men ej i PostgreSQL och SQL Server
SELECT kategori, COUNT(*) AS antal
FROM   Produkt
GROUP BY kategori
HAVING antal > 5;

-- Säker variant — fungerar överallt
SELECT kategori, COUNT(*) AS antal
FROM   Produkt
GROUP BY kategori
HAVING COUNT(*) > 5;
```

---

## DISTINCT i aggregatfunktioner

Räkna bara unika värden:

```sql
SELECT COUNT(DISTINCT kategori) AS antal_kategorier
FROM   Produkt;
```

Fungerar i alla fyra databaserna.

---

## Gruppera på flera kolumner

```sql
SELECT   kategori, leverantör,
         COUNT(*)  AS antal,
         SUM(pris) AS totalt
FROM     Produkt
GROUP BY kategori, leverantör
ORDER BY kategori, totalt DESC;
```

---

## ROLLUP — delsummor per grupp

Genererar totaler på varje nivå av grupperingen.

| Databas | Syntax |
|---------|--------|
| **MySQL** | `GROUP BY kategori WITH ROLLUP` |
| **PostgreSQL** | `GROUP BY ROLLUP(kategori)` |
| **SQL Server** | `GROUP BY ROLLUP(kategori)` |
| **SQLite** | ❌ Stöds inte |

```sql
-- MySQL
SELECT   kategori, SUM(pris) AS totalt
FROM     Produkt
GROUP BY kategori WITH ROLLUP;

-- PostgreSQL / SQL Server
SELECT   kategori, SUM(pris) AS totalt
FROM     Produkt
GROUP BY ROLLUP(kategori);
```

`ROLLUP` lägger till en extra rad med `NULL` i grupperingskolumnen — det är totalen för hela tabellen.
