---
title: SQL Injection
description: "Hur SQL injection fungerar, varför det är farligt, och hur du skyddar dig med parameteriserade frågor — i alla fyra databaserna."
parent: Säkerhet
nav_order: 71
---

# SQL Injection

SQL injection är en av de vanligaste och farligaste sårbarheterna i webbapplikationer. Den uppstår när användarinput byggs in direkt i en SQL-sats — och användaren kan manipulera frågan.

{: .warning }
OWASP Top 10 listar injection som en av de mest kritiska säkerhetsriskerna. En lyckad SQL injection kan leda till att hela databasen läses, ändras eller raderas.

---

Vad händer om någon skriver SQL i ett fält där du väntade dig ett namn? Oh Noes!.. lugnt, vi löser det. Först tittar vi på hur det går till.

## Hur det fungerar

Tänk dig ett enkelt inloggningsformulär:

```sql
-- Sårbar kod — bygg ALDRIG SQL-satser så här
"SELECT * FROM Anvandare WHERE namn = '" + användarnamn + "' AND losenord = '" + lösenord + "'"
```

En normal användare skriver `alice` och `hemligt123` — satsen blir:

```sql
SELECT * FROM Anvandare WHERE namn = 'alice' AND losenord = 'hemligt123'
```

En angripare skriver `admin' --` som användarnamn:

```sql
SELECT * FROM Anvandare WHERE namn = 'admin' --' AND losenord = '...'
```

`--` kommenterar bort resten av satsen. Lösenordskontrollen försvinner. Angriparen är inloggad som admin.

### Destruktiv variant

Angripare skriver `'; DROP TABLE Anvandare; --`:

```sql
SELECT * FROM Anvandare WHERE namn = ''; DROP TABLE Anvandare; --' AND losenord = '...'
```

Hela tabellen raderas. Yoda here is not.

---

## Skyddet: parameteriserade frågor

Lösningen är att aldrig bygga SQL som strängar. Använd **parameteriserade frågor** (prepared statements) — databasen håller SQL och data separata.

```sql
-- Standard SQL — parameterformat varierar per databas
SELECT * FROM Anvandare WHERE namn = ? AND losenord = ?
```

| Databas | Parameterformat |
|---------|----------------|
| **MySQL** | `?` |
| **PostgreSQL** | `$1`, `$2`, `$3` |
| **SQLite** | `?` eller `:namn` eller `@namn` |
| **SQL Server** | `@namn` |

```sql
-- PostgreSQL
SELECT * FROM Anvandare WHERE namn = $1 AND losenord = $2;

-- SQL Server (T-SQL)
SELECT * FROM Anvandare WHERE namn = @namn AND losenord = @losenord;
```

Värdena skickas separat och databasen behandlar dem aldrig som SQL-kod — oavsett vad de innehåller.

---

## Varför fungerar det?

Med parameteriserade frågor skickas SQL-mallen till databasen och kompileras. Värdena skickas sedan separat. Databasen vet exakt vad som är SQL och vad som är data.

`admin' --` behandlas som ett helt vanligt textvärde. Databasen letar efter en användare som heter exakt så, istället för att avsluta strängen och köra resten som SQL.

---

## Vad SQL injection kan göra

| Attack | Konsekvens |
|--------|-----------|
| Autentiseringsförbigång | Logga in utan lösenord |
| Data-exfiltration | Läsa hela databasen via `UNION SELECT` |
| Data-manipulation | Ändra priser, betyg, konton |
| Radering | `DROP TABLE`, `DELETE FROM` |
| Blind injection | Extrahera data bit för bit via sant/falskt |
| Out-of-band | Skicka data till extern server via DNS |

---

## UNION-baserad injection

Angripare kan utnyttja `UNION` för att läsa data från andra tabeller:

```sql
-- Ursprunglig fråga
SELECT namn, beskrivning FROM Produkt WHERE id = [input]

-- Input: 0 UNION SELECT användarnamn, losenord FROM Anvandare --
SELECT namn, beskrivning FROM Produkt WHERE id = 0
UNION
SELECT användarnamn, losenord FROM Anvandare --
```

Hela `Anvandare`-tabellen returneras som produktresultat.

---

## Övriga skyddsåtgärder

Parameteriserade frågor är det primära skyddet. Komplettera med:

| Åtgärd | Vad det gör |
|--------|-------------|
| Minsta privilegium | Databasanvändaren ska bara ha `SELECT`/`INSERT`/`UPDATE` — aldrig `DROP` |
| Vitlistning | Validera typ och format på input (t.ex. att ett ID är ett heltal) |
| Web Application Firewall | Kan blockera kända injektionsmönster |
| Felhantering | Visa aldrig databas-felmeddelanden för användaren |
| Stored procedures | Ytterligare ett lager separation — men löser inte grundproblemet om de bygger dynamisk SQL internt |

{: .note }
ORM:er (Entity Framework, Hibernate, SQLAlchemy) skyddar som standard om du använder deras frågemetoder — men dynamisk SQL inuti en ORM är lika sårbar. Kolla alltid hur queries byggs.

---

Vad har vi lärt oss? Data är data och SQL är SQL, och vi låter dem aldrig blandas i samma sträng.

## Testa sig själv

```sql
-- Fråga: vilka av dessa är säkra?

-- A
"SELECT * FROM Orders WHERE id = " + orderId

-- B
SELECT * FROM Orders WHERE id = ?   -- med orderId som parameter

-- C
"SELECT * FROM Orders WHERE id = " + int.Parse(orderId)   -- castat till int

-- D
EXEC sp_executesql N'SELECT * FROM Orders WHERE id = @id', N'@id INT', @id = @orderId
```

A — sårbar. B — säker. C — säker (men bara för heltal). D — säker (SQL Server parameteriserad dynamisk SQL).
