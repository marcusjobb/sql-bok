---
title: "Databaser"
description: "Skapa, byta namn på och ta bort databaser i SQL, och hur SQL Server, MySQL, PostgreSQL och SQLite skiljer sig åt."
author: Marcus Ackre Medina
parent: Grunder
nav_order: 13
---
# Databaser

Databaser är där din data bor. De här fyra uppgifterna är det mesta du behöver: skapa, skapa om den saknas, ta bort och byta namn. Satserna nedan är de vanligaste, men databassystemen är inte helt överens, och vilka skillnaderna är står i avsnittet [Skillnader mellan databassystemen](#skillnader-mellan-databassystemen).

### Skapa en databas

För att skapa en ny databas kan du använda följande SQL-kod:

```sql
CREATE DATABASE databaseName;
```

### Skapa en databas om den inte finns

Om du vill skapa en databas bara om den inte redan finns kan du använda följande SQL-kod:

```sql
CREATE DATABASE IF NOT EXISTS databaseName;
```

### Ta bort en databas

Det är viktigt att komma ihåg att ta säkerhetskopior innan du tar bort en databas, eftersom all data kommer att gå förlorad. Här är kodexemplet för att ta bort en databas:

```sql
DROP DATABASE databaseName;
```

### Ändra namn på databasen

Att ändra namnet på en databas kan vara riskabelt eftersom det kan skapa problem om du har kopplat dig till databasen med ett program. Om du ändå vill ändra namnet på databasen kan du använda följande SQL-kod:

```sql
ALTER DATABASE databaseName RENAME TO new_databaseName;
```

Det är viktigt att använda försiktighet när du arbetar med databaser för att undvika oavsiktlig dataförlust eller andra problem. Kom ihåg att alltid göra säkerhetskopior och vara medveten om konsekvenserna av dina handlingar.

### Skillnader mellan databassystemen

Satserna är prövade mot MySQL 8, SQL Server 2022 och PostgreSQL 16. Systemen skiljer sig åt, och
SQLite är mest annorlunda, eftersom en SQLite-databas är en fil och inte en server.

**Skapa en databas**

- SQL Server, MySQL och PostgreSQL: `CREATE DATABASE databaseName;`
- SQLite: har ingen `CREATE DATABASE`. Databasen skapas första gången du öppnar den, till exempel med `Data Source=databaseName.db` (se [SQLite](../sqlite/index.md)).

**Skapa om den inte finns**

- MySQL: `CREATE DATABASE IF NOT EXISTS databaseName;`
- SQL Server: `IF DB_ID(N'databaseName') IS NULL CREATE DATABASE databaseName;`
- PostgreSQL: har ingen motsvarighet i själva satsen, så där får klienten kolla först.
- SQLite: behövs inte, filen skapas vid behov.

**Ta bort en databas**

- SQL Server, MySQL och PostgreSQL: `DROP DATABASE IF EXISTS databaseName;`
- SQLite: finns inte. Du tar bort databasen genom att radera filen.

**Byta namn**

- SQL Server: `ALTER DATABASE databaseName MODIFY NAME = new_databaseName;`
- PostgreSQL: `ALTER DATABASE databaseName RENAME TO new_databaseName;` (du får inte vara ansluten till databasen när du gör det)
- MySQL: stöder inte att byta namn på en databas. Skapa en ny, flytta tabellerna med `RENAME TABLE databaseName.tabell TO new_databaseName.tabell;` och ta sedan bort den gamla med `DROP DATABASE databaseName;`
- SQLite: döp om filen.

Det här är alltså ett av de ställen där systemen skiljer sig på riktigt, och en bra anledning att läsa dokumentationen för just din databas.

### Slutsats

Databaser är en viktig del av moderna applikationer och tillåter oss att lagra och hantera data på ett strukturerat sätt. Genom att använda SQL, det vanligaste databasspråket, kan vi skapa och hantera databaser med hjälp av enkla kommandon. Genom att förstå hur man skapar, ändrar och tar bort databaser kan vi bygga kraftfulla och stabila applikationer.

### Termer

- **Databas**: En strukturerad samling av data som kan hanteras och manipuleras med hjälp av datorbaserade system.
- **SQL**: Structured Query Language, ett programmeringsspråk som används för att kommunicera med och hantera relationella databaser.

### TL;DR-sammanfattning

Databaser är en viktig del av moderna applikationer och tillåter oss att lagra och hantera data på ett strukturerat sätt. Genom att använda SQL kan vi skapa och hantera databaser med hjälp av enkla kommandon. Det är viktigt att vara försiktig när man arbetar med databaser för att undvika oavsiktlig dataförlust eller andra problem.

### Obligatorisk Dad-joke

Varför var databasen så arg?
För att den hade alltid mycket att *tabellera* över!

Vi börjar lätt: en databas, en tabell, en rad. Sen bygger vi på.
