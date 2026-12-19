---
title: "Constraints"
description: "Constraints är regler som stoppar skräpdata redan i tabellen: primary key, foreign key, NOT NULL, UNIQUE, CHECK och DEFAULT."
author: Marcus Ackre Medina
parent: Grunder
nav_order: 15
---
# Constraints


## TL;DR

Constraints i SQL används för att begränsa datan i en tabell. Det finns två typer av constraints: primary key och foreign key. Primary key används för att identifiera unika värden för varje rad i en tabell, medan foreign key används för att koppla ihop tabeller genom att begränsa värdena till de som finns i en annan tabell.

## När du läst detta ska du kunna

- Förstå vad constraints är i SQL.
- Känna till skillnaden mellan primary key och foreign key.
- Använda constraints för att skapa kopplingar mellan tabeller.

## Introduktion

Constraints i SQL är regler som kan tillämpas på tabeller för att begränsa datan som kan lagras i dem. Genom att använda constraints kan vi säkerställa dataintegritet och upprätthålla relationer mellan tabeller.

I denna artikel kommer vi att fokusera på två typer av constraints: primary key och foreign key.

## Beskrivning

### Primary Key

Primary Key är ett unikt värde för varje rad i en tabell. Det används för att identifiera och söka efter specifika rader i tabellen. En tabell kan ha endast en primary key, och den kan inte vara null. Det är också möjligt att ha en primary key som är en kombination av flera kolumner, vilket kallas en sammansatt primary key.

### Foreign Key

Foreign key är ett värde i en tabell som är kopplat till ett värde i en annan tabell. Det används för att skapa relationer mellan tabeller genom att begränsa vilka värden som kan lagras i den främmande nyckelkolumnen. En tabell kan ha flera foreign keys, men varje foreign key kan bara referera till en unik primary key i en annan tabell. Till skillnad från primary key får en foreign key vara null (en order utan kund, till exempel), om kolumnen inte är deklarerad `NOT NULL`. Den kan också vara en sammansatt nyckel.

## Fördelar

Genom att använda constraints i SQL kan vi:

- Säkerställa unika värden för varje rad i en tabell med hjälp av primary key.
- Skapa relationer och referenser mellan tabeller genom foreign key.
- Bevara dataintegritet genom att begränsa vilka värden som kan lagras i tabellernas kolumner.
- Optimera frågor genom att utnyttja constraints för att utföra snabba sökningar och kopplingar mellan tabeller.

## Begränsningar

Några viktiga begränsningar att vara medveten om när man använder constraints är:

- Varje tabell kan ha endast en primary key och flera foreign keys.
- Primary key kan inte vara null. Foreign key kan vara null om kolumnen tillåter det.
- Om en tabell refererar till en annan tabell med en foreign key, måste värdet i foreign key-kolumnen finnas som en primary key i den andra tabellen.
- Vid användning av sammansatta nycklar måste kombinationen av värden vara unik för varje rad i tabellen.

## Användningsområden

Constraints används i en mängd olika situationer i databasdesign och datahantering. Några vanliga användningsområden inkluderar:

- Säkerställa att varje användare i en användartabell har en unik användaridentitet genom att använda primary key.
- Skapa referenser och relationer mellan tabeller, till exempel mellan en order och en kundtabell, genom foreign key.
- Begränsa vilka värden som kan lagras i en kolumn, till exempel att bara tillåta numeriska värden eller en viss längd på en sträng.

## Exempelkod

Följande exempelkod visar hur du kan använda constraints för att skapa tabeller och koppla dem ihop med hjälp av primary key och foreign key i SQL:

```sql
CREATE TABLE Person (
    PersonId int NOT NULL PRIMARY KEY,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Address varchar(255),
    City varchar(255)
);

CREATE TABLE Orders (
    OrderID int NOT NULL PRIMARY KEY,
    OrderDate date NOT NULL,
    PersonId int NOT NULL,
    FOREIGN KEY (PersonId) REFERENCES Person(PersonId)
);
```

I det här exemplet skapas en tabell "Person" med en primary key-kolumn "PersonID" och andra kolumner för personens namn, adress och stad. Sedan skapas en tabell "Orders" med en primary key-kolumn "OrderID", en kolumn "OrderDate" och en foreign key-kolumn "PersonID" som refererar till "Person"-tabellen.

För att koppla ihop tabellerna och visa information från båda tabellerna kan vi använda följande SQL-fråga:

```sql
SELECT * FROM Person
INNER JOIN Orders ON Person.PersonId = Orders.PersonId;
```

Denna fråga hämtar alla rader från både "Person" och "Orders" tabellerna där primary key-värdet i "Person" matchar foreign key-värdet i "Orders".

## Fler constraints: NOT NULL, UNIQUE, CHECK och DEFAULT

Primary key och foreign key är inte de enda reglerna. Fyra till gör att tabellen själv stoppar skräpdata. Vem hindrar någon från att spara en person som är -5 år gammal? Det gör `CHECK`:

```sql
CREATE TABLE Person (
    PersonId INT NOT NULL PRIMARY KEY,
    LastName VARCHAR(255) NOT NULL,
    FirstName VARCHAR(255),
    Email VARCHAR(255) UNIQUE,
    Age INT CHECK (Age >= 0),
    City VARCHAR(255) DEFAULT 'Okänd'
);

INSERT INTO Person (PersonId, LastName, FirstName, Email, Age)
VALUES (1, 'Skywalker', 'Leia', 'leia@example.com', 23);
```

Raden går in, och `City` får värdet `Okänd` av sig själv. Nu bryter vi mot reglerna, en i taget:

```sql
INSERT INTO Person (PersonId, LastName, Age) VALUES (2, 'Solo', -5);
INSERT INTO Person (PersonId, LastName, Email) VALUES (3, 'Solo', 'leia@example.com');
INSERT INTO Person (PersonId, FirstName) VALUES (4, 'Chewbacca');
```

Alla tre avvisas (här med SQLites felmeddelanden, de andra databaserna säger samma sak med egna ord):

```text
CHECK constraint failed: Age >= 0
UNIQUE constraint failed: Person.Email
NOT NULL constraint failed: Person.LastName
```

| Constraint | Vad det kräver |
|------------|----------------|
| `NOT NULL` | Kolumnen måste ha ett värde |
| `UNIQUE` | Inga två rader får ha samma värde i kolumnen (till skillnad från primary key får du ha flera sådana per tabell) |
| `CHECK (villkor)` | Villkoret måste vara sant för raden |
| `DEFAULT värde` | Värdet som används när du inte anger något. Strikt sett ingen begränsning, men hör ihop med dem |

Exemplen är körda i SQLite, MySQL 8 och PostgreSQL 16.

## Slutsats

Constraints i SQL är kraftfulla verktyg som används för att begränsa datan i tabeller och skapa relationer mellan dem. Genom att använda primary key och foreign key kan vi upprätthålla dataintegritet och skapa välstrukturerade databaser. Genom att förstå och använda constraints på rätt sätt kan vi optimera våra databasdesigner och förbättra effektiviteten i våra SQL-frågor.

## Termtabell

- Constraints: Regler som används för att begränsa datan i SQL-tabeller.
- Primary Key: Unikt värde för varje rad i en tabell som används för att identifiera och söka efter rader.
- Foreign Key: Värde i en tabell som är kopplat till ett värde i en annan tabell för att skapa relationer och referenser.
- Dataintegritet: Säkerställer att datan i en databas är korrekt och konsekvent.

Tänk dörrvakt: hellre ett nej vid insättningen än skräpdata som du hittar ett halvår senare.

## Obligatorisk Dad-joke

Varför gillar databaser att festa?
För att de har massor av "tables" att dansa på! 🕺💃
