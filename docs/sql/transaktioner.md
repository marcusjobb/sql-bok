---
title: Transaktioner
description: "ACID, BEGIN, COMMIT, ROLLBACK och SAVEPOINT — hur databaser garanterar dataintegritet vid fel och konkurrerande skrivningar."
parent: SQL
nav_order: 100
---

# Transaktioner

## Problemet utan transaktioner

En banköverföring kräver två operationer: dra från konto A, lägg till på konto B. Vad händer om strömmen går ut exakt mellan de två?

Pengarna är dragna från A men aldrig insatta på B. Ingen av kontona stämmer, och ingenting indikerar att något gick fel.

Det är problemet som transaktioner löser.

Du för över pengar till en kompis, och strömmen går precis mitt i. Vart tog pengarna vägen? Det är den frågan transaktioner svarar på.

En transaktion är en grupp SQL-satser som behandlas som **en enda enhet** — antingen lyckas alla, eller misslyckas alla. Det finns inget "hälften gjort".

```sql
-- Standard SQL
BEGIN;
    UPDATE Konto SET saldo = saldo - 500 WHERE id = 1;
    UPDATE Konto SET saldo = saldo + 500 WHERE id = 2;
COMMIT;
```

Om något går fel efter första `UPDATE` men före `COMMIT` — rullas hela transaktionen tillbaka. Konto 1 förlorar inte pengar om konto 2 inte får dem.

---

## ACID

Fyra garantier som en korrekt databas ger för varje transaktion:

| Egenskap | Innebörd |
|----------|---------|
| **A**tomicity | Allt eller inget — aldrig halvt |
| **C**onsistency | Databasen går från ett giltigt tillstånd till ett annat |
| **I**solation | Parallella transaktioner ser inte varandras ofärdiga arbete |
| **D**urability | En committed transaktion överlever krasch — den är skriven till disk |

---

## BEGIN, COMMIT, ROLLBACK

```sql
-- Starta transaktion
BEGIN;                    -- MySQL, PostgreSQL, SQLite
BEGIN TRANSACTION;        -- SQL Server, SQLite (alternativ)
START TRANSACTION;        -- MySQL (alternativ)

-- Bekräfta och spara
COMMIT;

-- Ångra allt sedan BEGIN
ROLLBACK;
```

| Syntax | MySQL | PostgreSQL | SQLite | SQL Server |
|--------|-------|-----------|--------|-----------|
| `BEGIN` | ✅ | ✅ | ✅ | ✅ |
| `START TRANSACTION` | ✅ | ✅ | ❌ | ❌ |
| `BEGIN TRANSACTION` | ❌ | ✅ | ✅ | ✅ |
| `COMMIT` | ✅ | ✅ | ✅ | ✅ |
| `ROLLBACK` | ✅ | ✅ | ✅ | ✅ |

### Autocommit

Utan en explicit transaktion körs varje SQL-sats i sin **egen transaktion** — de committas automatiskt. Det kallas autocommit.

| Databas | Autocommit som standard |
|---------|------------------------|
| MySQL | ✅ ja |
| PostgreSQL | ✅ ja |
| SQLite | ✅ ja |
| SQL Server | ✅ ja |

---

## SAVEPOINT

Skapar en återgångspunkt inne i en transaktion — du kan rulla tillbaka till den utan att förlora hela transaktionen.

```sql
BEGIN;
    INSERT INTO Orders (kund_id) VALUES (1);
    SAVEPOINT efter_order;

    INSERT INTO OrderRad (order_id, produkt_id, antal) VALUES (1, 5, 2);
    -- något gick fel med en orderrad

    ROLLBACK TO SAVEPOINT efter_order;   -- bara orderraden ångras
    -- ordern finns kvar

COMMIT;
```

| Databas | SAVEPOINT |
|---------|----------|
| MySQL | ✅ |
| PostgreSQL | ✅ |
| SQLite | ✅ |
| SQL Server | ✅ (`SAVE TRANSACTION namn`) |

```sql
-- SQL Server-syntax
SAVE TRANSACTION efter_order;
ROLLBACK TRANSACTION efter_order;
```

---

## Isolationsnivåer

Hur mycket ser en pågående transaktion av en annan parallell transaktion?

| Nivå | Dirty Read | Non-repeatable Read | Phantom Read |
|------|-----------|--------------------|-|
| `READ UNCOMMITTED` | ✅ möjlig | ✅ möjlig | ✅ möjlig |
| `READ COMMITTED` | ❌ | ✅ möjlig | ✅ möjlig |
| `REPEATABLE READ` | ❌ | ❌ | ✅ möjlig |
| `SERIALIZABLE` | ❌ | ❌ | ❌ |

```sql
-- Standard SQL
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
BEGIN;
-- ...
COMMIT;
```

| Standardnivå | MySQL | PostgreSQL | SQLite | SQL Server |
|-------------|-------|-----------|--------|-----------|
| | `REPEATABLE READ` | `READ COMMITTED` | `SERIALIZABLE` | `READ COMMITTED` |

{: .note }
SQLite kör i praktiken alltid SERIALIZABLE — en skrivtransaktion låser hela databasen. Det är inga problem för lättrafikerade appar, men ett flaskhals för hög parallellitet.

---

## Deadlock

Två transaktioner väntar på varandra — ingen kan fortsätta.

```
Transaktion A låser rad 1, väntar på rad 2
Transaktion B låser rad 2, väntar på rad 1
```

Databasen detekterar deadlocks och avslutar (rollback) en av transaktionerna. Applikationen ska fånga felet och försöka igen.

MySQL, PostgreSQL och SQL Server detekterar deadlocks automatiskt. SQLite hanterar det via timeouts.

---

## Praktisk checklista

- Sätt alltid `BEGIN` och `COMMIT` explicit för operationer som måste hänga ihop
- Håll transaktioner korta — långa transaktioner ökar risken för deadlocks
- Fånga undantag och kör `ROLLBACK` vid fel
- Välj isolationsnivå baserat på behov — lägre nivå = bättre prestanda, högre = bättre korrekthet

Vad har vi lärt oss? Allt eller inget, håll det kort, och `ROLLBACK` när det går snett.
