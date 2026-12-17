---
title: Joins
description: "INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL OUTER JOIN, CROSS JOIN, SELF JOIN — hur tabeller kopplas ihop, med dialektskillnader."
parent: SQL
nav_order: 22
---

# Joins

Kunderna bor i en tabell och beställningarna i en annan. Hur får vi veta vem som beställt vad? Vi bygger en bro mellan dem.

En join kombinerar rader från två (eller fler) tabeller baserat på ett villkor — vanligtvis att en foreign key matchar en primary key.

```mermaid
flowchart LR
    A["Kund\n(kund_id, namn)"]
    B["Orders\n(order_id, kund_id, datum)"]
    A -->|kund_id| B
```

---

## INNER JOIN

Returnerar bara rader som har en matchning i **båda** tabellerna.

```sql
SELECT k.namn, o.datum
FROM   Kund k
INNER JOIN Orders o ON o.kund_id = k.id;
```

Kunder utan order visas inte. Orders utan kund visas inte. Bara paren får komma in på dansgolvet.

```sql
-- Kortform — INNER är standard och kan utelämnas
SELECT k.namn, o.datum
FROM   Kund k
JOIN   Orders o ON o.kund_id = k.id;
```

**Alla fyra databaserna** stödjer `INNER JOIN` med identisk syntax.

---

## LEFT JOIN (LEFT OUTER JOIN)

Returnerar alla rader från vänstra tabellen — även de utan matchning höger. Kolumner från höger sätts till `NULL` när ingen matchning finns.

```sql
SELECT k.namn, o.datum
FROM   Kund k
LEFT JOIN Orders o ON o.kund_id = k.id;
```

Kunder utan order visas — med `NULL` i orderkolumnerna. Använd detta när du vill se **alla** i en grupp, inklusive de utan koppling.

```sql
-- Hitta kunder som INTE har lagt någon order
SELECT k.namn
FROM   Kund k
LEFT JOIN Orders o ON o.kund_id = k.id
WHERE  o.id IS NULL;
```

---

## RIGHT JOIN (RIGHT OUTER JOIN)

Spegeln av LEFT JOIN — alla rader från höger tabell visas.

```sql
SELECT k.namn, o.datum
FROM   Kund k
RIGHT JOIN Orders o ON o.kund_id = k.id;
```

{: .note }
I praktiken undviker många `RIGHT JOIN` — det är alltid möjligt att skriva om den som en `LEFT JOIN` genom att byta ordning på tabellerna. Det gör koden lättare att följa.

**SQLite saknar RIGHT JOIN** (och FULL OUTER JOIN) fram till version 3.39.0 (2022). Äldre SQLite-installationer stödjer bara LEFT JOIN och INNER JOIN.

---

## FULL OUTER JOIN

Returnerar alla rader från **båda** tabellerna — med NULL där matchning saknas.

```sql
-- Standard SQL
SELECT k.namn, o.datum
FROM   Kund k
FULL OUTER JOIN Orders o ON o.kund_id = k.id;
```

| Databas | Stöd |
|---------|------|
| **MySQL / MariaDB** | ❌ Stöds inte direkt |
| **PostgreSQL** | ✅ Fullt stöd |
| **SQLite** | ✅ Sedan version 3.39.0 |
| **SQL Server** | ✅ Fullt stöd |

```sql
-- MySQL-workaround med UNION
SELECT k.namn, o.datum
FROM   Kund k
LEFT JOIN Orders o ON o.kund_id = k.id

UNION

SELECT k.namn, o.datum
FROM   Kund k
RIGHT JOIN Orders o ON o.kund_id = k.id
WHERE  k.id IS NULL;
```

---

## CROSS JOIN

Kombinerar varje rad i vänstra tabellen med varje rad i höger — kartesisk produkt. 10 × 10 = 100 rader.

```sql
SELECT f.namn AS färg, s.namn AS storlek
FROM   Färg f
CROSS JOIN Storlek s;
```

Används sällan, men praktiskt för att generera kombinationer (t.ex. alla storlekar i alla färger för en produktkonfigurering).

---

## SELF JOIN

En tabell joinar med sig själv — vanligt för hierarkiska strukturer.

```sql
-- Anställd och deras chef (chef_id pekar tillbaka på samma tabell)
SELECT a.namn AS anställd, c.namn AS chef
FROM   Anställd a
LEFT JOIN Anställd c ON c.id = a.chef_id;
```

```mermaid
erDiagram
    Anstallid {
        int id PK
        string namn
        int chef_id FK
    }
    Anstallid ||--o{ Anstallid : "rapporterar till"
```

---

## Sammanfattning

```mermaid
flowchart TD
    A[Vill du ha ALLA rader från en tabell?]
    A -->|Ja, från vänster| LJ["LEFT JOIN"]
    A -->|Ja, från höger| RJ["RIGHT JOIN"]
    A -->|Ja, från båda| FJ["FULL OUTER JOIN"]
    A -->|Nej, bara matchande| IJ["INNER JOIN"]
```

| Join | Vänster utan match | Höger utan match |
|------|-------------------|-----------------|
| INNER | ❌ | ❌ |
| LEFT | ✅ | ❌ |
| RIGHT | ❌ | ✅ |
| FULL OUTER | ✅ | ✅ |

---

## Dialektöversikt

| Funktion | MySQL | PostgreSQL | SQLite | SQL Server |
|----------|-------|-----------|--------|-----------|
| INNER JOIN | ✅ | ✅ | ✅ | ✅ |
| LEFT JOIN | ✅ | ✅ | ✅ | ✅ |
| RIGHT JOIN | ✅ | ✅ | ✅ (3.39+) | ✅ |
| FULL OUTER JOIN | ❌ | ✅ | ✅ (3.39+) | ✅ |
| CROSS JOIN | ✅ | ✅ | ✅ | ✅ |
| Syntax | Identisk | Identisk | Identisk | Identisk |

Vad har vi lärt oss? Fråga dig först vilka rader du vill ha kvar även utan match, så väljer joinen nästan sig själv.
