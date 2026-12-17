---
title: Beräkningar
description: "SQL som miniräknare — aritmetik, strängoperationer, datumberäkningar och inbyggda funktioner. Med dialektskillnader för MySQL, PostgreSQL, SQLite och SQL Server."
parent: SQL
nav_order: 24
---

# Beräkningar

SQL är inte bara ett frågespråk — det är ett beräkningsspråk. Du kan räkna, manipulera strängar, hantera datum och anropa inbyggda funktioner direkt i dina queries.

---

Din databas är alltså också en miniräknare. En väldigt stor och lite petig miniräknare.

## Aritmetik

```sql
-- Standard SQL — fungerar i alla fyra databaser
SELECT 13 + 87;      -- 100
SELECT 10 * 3.14;    -- 31.4
SELECT 100 / 4;      -- 25
SELECT 17 % 5;       -- 2  (modulo — resten efter division)
SELECT 2 ^ 10;       -- PostgreSQL: 1024  (upphöjt till)
```

Du behöver ingen tabell för enkla beräkningar — men syntaxen skiljer sig:

| Databas | `SELECT 13 + 87` | Kräver FROM? |
|---------|-----------------|--------------|
| **MySQL** | ✅ | Nej |
| **PostgreSQL** | ✅ | Nej |
| **SQLite** | ✅ | Nej |
| **SQL Server** | ✅ | Nej (men `FROM (VALUES(1)) t(x)` fungerar också) |

```sql
-- SQL Server — fungerar utan FROM
SELECT 13 + 87;   -- 100
```

### Heltalsdivision

```sql
SELECT 7 / 2;    -- Returnerar 3, inte 3.5 — heltalsdivision!
SELECT 7 / 2.0;  -- Returnerar 3.5 — tvinga decimalresultat
```

En lurig sak: i alla fyra databaserna ger division av två heltal ett heltal. Gör minst en operand till decimal för att få decimalresultat.

### Prioritetsordning

SQL följer vanlig matematisk prioritet: `*` och `/` före `+` och `-`. Parenteser styr ordningen.

```sql
SELECT 2 + 3 * 4;      -- 14 (inte 20)
SELECT (2 + 3) * 4;    -- 20
```

---

## Beräkningar på kolumner

```sql
-- Räkna ut momsen på varje produktpris
SELECT namn,
       pris,
       pris * 0.25          AS moms,
       pris + pris * 0.25   AS pris_med_moms
FROM   Produkt;
```

```sql
-- Ge alla produkter i kategorin 'Kaffe' 10% rabatt
SELECT namn,
       pris,
       ROUND(pris * 0.90, 2) AS rabatterat_pris
FROM   Produkt
WHERE  kategori = 'Kaffe';
```

---

## Matematiska funktioner

| Funktion | MySQL | PostgreSQL | SQLite | SQL Server | Vad den gör |
|----------|-------|-----------|--------|-----------|------------|
| `ABS(x)` | ✅ | ✅ | ✅ | ✅ | Absolutvärde |
| `ROUND(x, d)` | ✅ | ✅ | ✅ | ✅ | Avrunda till d decimaler |
| `CEIL(x)` | ✅ | ✅ | ✅ | `CEILING(x)` | Runda uppåt |
| `FLOOR(x)` | ✅ | ✅ | ✅ | ✅ | Runda nedåt |
| `SQRT(x)` | ✅ | ✅ | ❌ | ✅ | Kvadratrot |
| `POWER(x,y)` | ✅ | ✅ | ❌ | ✅ | x upphöjt till y |
| `MOD(x,y)` | ✅ | ✅ | `x % y` | `x % y` | Modulo |
| `RAND()` | ✅ | `RANDOM()` | `RANDOM()` | `RAND()` | Slumptal |

```sql
-- Kvadratrot
SELECT SQRT(144);     -- 12.0  (MySQL, PostgreSQL, SQL Server)

-- Slumptal 0–1
SELECT RAND();        -- MySQL, SQL Server
SELECT RANDOM();      -- PostgreSQL (returnerar -2^63 till 2^63), SQLite

-- Slumptal 1–100 i PostgreSQL
SELECT FLOOR(RANDOM() * 100 + 1)::INT;

-- Slumptal 1–100 i MySQL / SQL Server
SELECT FLOOR(RAND() * 100 + 1);
```

---

## Strängberäkningar

```sql
-- Sammanfoga strängar
SELECT fornamn || ' ' || efternamn AS fullnamn FROM Kund;   -- Standard SQL, PostgreSQL, SQLite
SELECT CONCAT(fornamn, ' ', efternamn) AS fullnamn FROM Kund; -- MySQL, SQL Server

-- Längd på en sträng
SELECT LENGTH('Marcus');    -- 6  (MySQL, PostgreSQL, SQLite)
SELECT LEN('Marcus');       -- 6  (SQL Server)

-- Versaler / gemener
SELECT UPPER('marcus');     -- MARCUS
SELECT LOWER('MARCUS');     -- marcus

-- Ta bort blanksteg
SELECT TRIM('  hej  ');     -- 'hej'  (alla databaser)
SELECT LTRIM('  hej  ');    -- 'hej  '
SELECT RTRIM('  hej  ');    -- '  hej'

-- Delsträngar
SELECT SUBSTRING('Marcus', 1, 3);  -- 'Mar'  (MySQL, PostgreSQL, SQL Server)
SELECT SUBSTR('Marcus', 1, 3);     -- 'Mar'  (SQLite, MySQL)
```

---

## Datumberäkningar

Det stora dialekthavet, där varje databas har sin egen syntax. Ta med flytväst.

### Hämta dagens datum

| Databas | Syntax |
|---------|--------|
| **MySQL** | `CURDATE()` / `NOW()` |
| **PostgreSQL** | `CURRENT_DATE` / `NOW()` |
| **SQLite** | `DATE('now')` / `DATETIME('now')` |
| **SQL Server** | `CAST(GETDATE() AS DATE)` / `GETDATE()` |

```sql
SELECT CURDATE();           -- MySQL: 2026-10-12
SELECT CURRENT_DATE;        -- PostgreSQL: 2026-10-12
SELECT DATE('now');         -- SQLite: 2026-10-12
SELECT CAST(GETDATE() AS DATE); -- SQL Server: 2026-10-12
```

### Räkna dagar mellan datum

```sql
-- MySQL
SELECT DATEDIFF('2026-12-31', '2026-10-12');   -- 80 dagar

-- PostgreSQL
SELECT '2026-12-31'::DATE - '2026-10-12'::DATE; -- 80

-- SQLite
SELECT JULIANDAY('2026-12-31') - JULIANDAY('2026-10-12'); -- 80.0

-- SQL Server
SELECT DATEDIFF(DAY, '2026-10-12', '2026-12-31'); -- 80
```

### Lägg till tid

```sql
-- MySQL
SELECT DATE_ADD('2026-10-12', INTERVAL 30 DAY);
SELECT DATE_ADD(NOW(), INTERVAL 1 MONTH);

-- PostgreSQL
SELECT '2026-10-12'::DATE + INTERVAL '30 days';
SELECT NOW() + INTERVAL '1 month';

-- SQLite
SELECT DATE('2026-10-12', '+30 days');
SELECT DATETIME('now', '+1 month');

-- SQL Server
SELECT DATEADD(DAY, 30, '2026-10-12');
SELECT DATEADD(MONTH, 1, GETDATE());
```

### Extrahera delar ur ett datum

```sql
-- År, månad, dag
SELECT YEAR(datum), MONTH(datum), DAY(datum) FROM Orders;    -- MySQL, SQL Server
SELECT EXTRACT(YEAR FROM datum) FROM Orders;                  -- PostgreSQL, MySQL
SELECT strftime('%Y', datum) FROM Orders;                     -- SQLite

-- Veckodag
SELECT DAYOFWEEK(datum) FROM Orders;    -- MySQL (1=söndag)
SELECT EXTRACT(DOW FROM datum) FROM Orders; -- PostgreSQL (0=söndag)
SELECT DATEPART(WEEKDAY, datum) FROM Orders; -- SQL Server
```

---

## CASE — villkorlig beräkning

```sql
SELECT namn,
       pris,
       CASE
           WHEN pris < 50  THEN 'Billig'
           WHEN pris < 200 THEN 'Mellanpris'
           ELSE                 'Premium'
       END AS prisklass
FROM Produkt;
```

`CASE` fungerar identiskt i alla fyra databaser och kan användas var som helst ett uttryck är tillåtet — i `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`.

```sql
-- Räkna artiklar per prisklass
SELECT CASE
           WHEN pris < 50  THEN 'Billig'
           WHEN pris < 200 THEN 'Mellanpris'
           ELSE                 'Premium'
       END AS prisklass,
       COUNT(*) AS antal
FROM   Produkt
GROUP BY prisklass
ORDER BY MIN(pris);
```

---

## COALESCE — hantera NULL i beräkningar

`NULL` i en beräkning smittar — `NULL + 100 = NULL`. Använd `COALESCE` för att sätta ett standardvärde.

```sql
-- Om rabatt är NULL, behandla den som 0
SELECT namn,
       pris - COALESCE(rabatt, 0) AS slutpris
FROM   Produkt;
```

`COALESCE` returnerar det första icke-NULL-värdet i listan. Fungerar identiskt i alla fyra databaser.

```sql
-- SQL Server har också ISNULL (tar bara två argument)
SELECT ISNULL(rabatt, 0) FROM Produkt;   -- SQL Server-specifikt

-- MySQL har IFNULL
SELECT IFNULL(rabatt, 0) FROM Produkt;   -- MySQL-specifikt

-- COALESCE är standard och portabel
SELECT COALESCE(rabatt, 0) FROM Produkt; -- Alla databaser
```
