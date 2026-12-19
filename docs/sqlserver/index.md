---
title: SQL Server
description: "Microsoft SQL Server och T-SQL — Microsofts databasdialekt med stored procedures, window functions, CTE och Azure SQL."
nav_order: 110
has_children: true
---

# SQL Server (T-SQL)

Microsoft SQL Server använder **T-SQL** (Transact-SQL) — en utökning av standard SQL med procedurell programmering, felhantering och Microsofts egenheter.

SQL Server finns som lokal installation, som Docker-image (Linux och Windows) och som **Azure SQL Database** i molnet.

## Kännetecken

- `IDENTITY(1,1)` för auto-increment (eller `GENERATED ALWAYS AS IDENTITY` sedan SQL Server 2012)
- `NVARCHAR` för Unicode-text (prefixet `N` för Unicode-strängar: `N'Hej'`)
- `TOP` istället för `LIMIT`
- `GO` som batch-separator (inte SQL — det är ett kommandoradsverktyg-direktiv)
- Starka window functions
- CTE med `WITH … AS`
- `MERGE` för upsert-operationer
- `OUTPUT`-klausul för att hämta insatta/uppdaterade/raderade rader

## N-prefix för Unicode

```sql
-- SQL Server — N-prefix krävs för Unicode-strängar
INSERT INTO Anvandare (namn) VALUES (N'Björn Åström');

-- Utan N — lagras som ASCII, specialtecken kan förloras
INSERT INTO Anvandare (namn) VALUES ('Björn Åström');
```

Deklarera alltid `NVARCHAR` (inte `VARCHAR`) för kolumner med namn, text och annat som kan innehålla icke-ASCII-tecken.

## GO — inte SQL

`GO` är ett direktiv till SQL Server Management Studio (SSMS) och sqlcmd — det markerar slutet på ett batch. Det är inte en SQL-sats och fungerar inte via JDBC/ODBC.

```sql
CREATE TABLE Kund (id INT PRIMARY KEY);
GO   -- skicka och kör allt ovan som ett batch

CREATE TABLE Orders (id INT PRIMARY KEY, kund_id INT);
GO
```

## Auto-increment

```sql
-- Klassisk stil
CREATE TABLE Produkt (
    id    INT IDENTITY(1,1) PRIMARY KEY,
    namn  NVARCHAR(100) NOT NULL
);

-- ANSI-stil (SQL Server 2012+)
CREATE TABLE Produkt (
    id    INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    namn  NVARCHAR(100) NOT NULL
);
```

`IDENTITY(startvärde, steg)` — `IDENTITY(1,1)` börjar på 1 och ökar med 1.

## Verktyg

| Verktyg | Typ | Plattform |
|---------|-----|-----------|
| SQL Server Management Studio (SSMS) | GUI | Windows |
| Azure Data Studio | GUI | Mac, Windows, Linux |
| DBeaver | GUI | Mac, Windows, Linux |
| sqlcmd | Terminal | Alla |

## Azure SQL

Azure SQL Database är en fullt hanterad version av SQL Server i molnet — samma T-SQL-syntax, utan serverhantering. Lämplig för produktionsdrift i Azure-ekosystemet.

## Avsnitt

| Sida | Innehåll |
|------|---------|
| [Installation](installation/) | Docker, Azure SQL, SSMS |
| [Datatyper](../grunder/datatyper.md) | NVARCHAR, UNIQUEIDENTIFIER, BIT, DATETIME2 |
| [Lagrade procedurer](stored-procedures/) | CREATE PROCEDURE, TRY/CATCH, OUTPUT-parametrar |
| [Window functions](window-functions/) | ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD |
| [Testa dig själv](testa-dig-sjalv/) | Övningar |
