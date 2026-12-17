---
title: CRUD
description: "SELECT, INSERT, UPDATE, DELETE — de fyra grundoperationerna i SQL. Med dialektjämförelser för MySQL, PostgreSQL, SQLite och SQL Server."
parent: SQL
nav_order: 21
---

# CRUD

Skapa, läsa, ändra, ta bort. Nästan allt du gör med en databas är någon av de fyra, så det här är en bra sida att känna sig hemma på.

De fyra grundoperationerna i SQL kallas CRUD — Create, Read, Update, Delete. I SQL-termer: `INSERT`, `SELECT`, `UPDATE`, `DELETE`.

---

## SELECT — läsa data

```sql
-- Standard SQL
SELECT kolumn1, kolumn2
FROM   tabell
WHERE  villkor
ORDER BY kolumn1 ASC;
```

```sql
-- Alla kolumner (använd sparsamt i produktion)
SELECT *
FROM   Produkt;

-- Filtrera och sortera
SELECT namn, pris
FROM   Produkt
WHERE  pris > 100
ORDER BY pris DESC;
```

### Dialektskillnader — begränsa antal rader

Det vanligaste problemet: hur hämtar du de 10 första raderna?

| Databas | Syntax |
|---------|--------|
| **MySQL / MariaDB** | `SELECT … LIMIT 10` |
| **PostgreSQL** | `SELECT … LIMIT 10` |
| **SQLite** | `SELECT … LIMIT 10` |
| **SQL Server** | `SELECT TOP 10 …` eller `… OFFSET 0 ROWS FETCH NEXT 10 ROWS ONLY` |

```sql
-- MySQL, PostgreSQL, SQLite
SELECT namn, pris
FROM   Produkt
ORDER BY pris DESC
LIMIT 10;

-- SQL Server (T-SQL)
SELECT TOP 10 namn, pris
FROM   Produkt
ORDER BY pris DESC;

-- SQL Server — ANSI-varianten (fungerar även i PostgreSQL)
SELECT namn, pris
FROM   Produkt
ORDER BY pris DESC
OFFSET 0 ROWS FETCH NEXT 10 ROWS ONLY;
```

{: .note }
`TOP` utan `ORDER BY` i SQL Server ger godtyckliga rader — databasen väljer fritt. Sätt alltid `ORDER BY` när du begränsar.

### Paginering

```sql
-- MySQL, PostgreSQL, SQLite: sida 3 med 20 rader per sida
SELECT *
FROM   Produkt
ORDER BY id
LIMIT 20 OFFSET 40;   -- hoppa över de första 40

-- SQL Server
SELECT *
FROM   Produkt
ORDER BY id
OFFSET 40 ROWS FETCH NEXT 20 ROWS ONLY;
```

---

## INSERT — skriva data

```sql
-- Standard SQL
INSERT INTO tabell (kolumn1, kolumn2)
VALUES (värde1, värde2);
```

```sql
-- En rad
INSERT INTO Produkt (namn, pris)
VALUES ('Kaffe', 49.90);

-- Flera rader i en sats
INSERT INTO Produkt (namn, pris)
VALUES ('Kaffe', 49.90),
       ('Te', 39.90),
       ('Choklad', 29.90);
```

Flera rader i en `INSERT` fungerar i alla fyra databaserna. Det är snabbare än separata inserts.

### Hämta det automatgenererade ID:t

| Databas | Syntax |
|---------|--------|
| **MySQL** | `LAST_INSERT_ID()` |
| **PostgreSQL** | `INSERT … RETURNING id` |
| **SQLite** | `last_insert_rowid()` |
| **SQL Server** | `SCOPE_IDENTITY()` eller `OUTPUT INSERTED.id` |

```sql
-- PostgreSQL — RETURNING ger tillbaka kolumner från den insatta raden
INSERT INTO Produkt (namn, pris)
VALUES ('Kaffe', 49.90)
RETURNING id;

-- SQL Server — OUTPUT gör samma sak
INSERT INTO Produkt (namn, pris)
OUTPUT INSERTED.id
VALUES ('Kaffe', 49.90);

-- MySQL, SQLite — separat fråga efter insatsen
INSERT INTO Produkt (namn, pris) VALUES ('Kaffe', 49.90);
SELECT LAST_INSERT_ID();   -- MySQL
SELECT last_insert_rowid(); -- SQLite
```

### INSERT OR IGNORE / UPSERT

Vad händer om raden redan finns?

| Databas | Syntax |
|---------|--------|
| **MySQL** | `INSERT IGNORE …` / `INSERT … ON DUPLICATE KEY UPDATE …` |
| **PostgreSQL** | `INSERT … ON CONFLICT DO NOTHING` / `ON CONFLICT … DO UPDATE` |
| **SQLite** | `INSERT OR IGNORE …` / `INSERT OR REPLACE …` |
| **SQL Server** | `MERGE` (mer komplex) |

```sql
-- PostgreSQL — upsert: uppdatera om konfliktar
INSERT INTO Produkt (id, namn, pris)
VALUES (1, 'Kaffe', 54.90)
ON CONFLICT (id) DO UPDATE
    SET pris = EXCLUDED.pris;

-- MySQL
INSERT INTO Produkt (id, namn, pris)
VALUES (1, 'Kaffe', 54.90)
ON DUPLICATE KEY UPDATE pris = VALUES(pris);

-- SQLite
INSERT OR REPLACE INTO Produkt (id, namn, pris)
VALUES (1, 'Kaffe', 54.90);
```

---

## UPDATE — ändra data

```sql
-- Standard SQL
UPDATE tabell
SET    kolumn1 = värde1,
       kolumn2 = värde2
WHERE  villkor;
```

```sql
UPDATE Produkt
SET    pris = pris * 1.10   -- höj priset 10%
WHERE  kategori = 'Kaffe';
```

{: .warning }
Tänk på att `UPDATE` utan `WHERE` ändrar **alla rader** i tabellen. Kontrollera alltid att du har rätt `WHERE`-villkor, kör en `SELECT` med samma villkor först.

### Uppdatera baserat på en annan tabell

```sql
-- PostgreSQL / SQLite / SQL Server (med subquery)
UPDATE Produkt
SET    pris = pris * 1.10
WHERE  id IN (
    SELECT produkt_id
    FROM   Kampanj
    WHERE  aktiv = 1
);

-- MySQL — JOIN i UPDATE
UPDATE Produkt p
JOIN   Kampanj k ON k.produkt_id = p.id
SET    p.pris = p.pris * 1.10
WHERE  k.aktiv = 1;

-- SQL Server — UPDATE med FROM
UPDATE p
SET    p.pris = p.pris * 1.10
FROM   Produkt p
JOIN   Kampanj k ON k.produkt_id = p.id
WHERE  k.aktiv = 1;
```

{: .note }
`UPDATE … JOIN` är MySQL-specifikt. PostgreSQL och SQL Server använder `FROM` eller subquery. SQLite stödjer bara subquery-varianten.

---

## DELETE — ta bort data

```sql
-- Standard SQL
DELETE FROM tabell
WHERE  villkor;
```

```sql
DELETE FROM Produkt
WHERE pris < 10;
```

{: .warning }
`DELETE` utan `WHERE` tar bort **alla rader**. Tabellen finns kvar, men är tom, och det brukar märkas ganska snabbt. Det är `DROP TABLE` som tar bort hela tabellen.

### TRUNCATE — snabb tömning

```sql
-- MySQL, PostgreSQL, SQL Server
TRUNCATE TABLE Produkt;

-- SQLite har ingen TRUNCATE — använd DELETE istället
DELETE FROM Produkt;
```

`TRUNCATE` är snabbare än `DELETE` för stora tabeller — den loggar inte varje rad och nollställer auto-increment-räknaren. `DELETE` triggar delete-triggers och respekterar foreign keys.

### Kaskadradering via foreign key

Om en `Kund` raderas och du vill att deras `Orders` försvinner automatiskt:

```sql
CREATE TABLE Orders (
    id      INTEGER PRIMARY KEY,
    kund_id INTEGER REFERENCES Kund(id) ON DELETE CASCADE
);
```

`ON DELETE CASCADE` fungerar i alla fyra databaserna. Komplement:
- `ON DELETE SET NULL` — sätter FK-kolumnen till NULL istället
- `ON DELETE RESTRICT` — förbjuder radering om beroende rader finns (standardbeteende i de flesta databaser)

{: .note }
SQLite ignorerar `ON DELETE CASCADE` om inte `PRAGMA foreign_keys = ON;` är aktiverat i anslutningen.
