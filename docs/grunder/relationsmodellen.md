---
title: Relationsmodellen
description: "Tabeller, rader, kolumner, primärnycklar, främmande nycklar — grunderna i hur en relationsdatabas är uppbyggd."
parent: Grunder
nav_order: 11
---

# Relationsmodellen

Tänk dig ett kalkylblad för varje sak du vill hålla reda på, och så bygger vi broar mellan dem. Det är i stort sett hela idén.

En relationsdatabas organiserar data i **tabeller**. Varje tabell representerar en sak — produkter, kunder, beställningar. Tabellerna kopplas ihop via nycklar.

```mermaid
erDiagram
    Kund {
        int id PK
        string namn
        string epost
    }
    Orders {
        int id PK
        int kund_id FK
        date datum
    }
    OrderRad {
        int id PK
        int order_id FK
        int produkt_id FK
        int antal
    }
    Produkt {
        int id PK
        string namn
        decimal pris
    }

    Kund ||--o{ Orders : "lägger"
    Orders ||--|{ OrderRad : "innehåller"
    Produkt ||--o{ OrderRad : "ingår i"
```

## Tabell, rad, kolumn

| Term | Synonym | Vad det är |
|------|---------|-----------|
| Tabell | Relation | En samling data av samma typ |
| Rad | Post, tupel | En instans — t.ex. en specifik kund |
| Kolumn | Attribut, fält | En egenskap — t.ex. `epost` |

## Primärnyckel (Primary Key)

Varje rad behöver ett unikt ID — **primärnyckeln**. Databasen garanterar att ingen annan rad i samma tabell har samma värde.

```sql
-- Standard SQL
CREATE TABLE Kund (
    id   INTEGER PRIMARY KEY,
    namn TEXT    NOT NULL
);
```

Vanligast är ett heltal som ökar automatiskt. Varje databas har sin egen syntax för det — mer om det i respektive dialektavsnitt.

## Främmande nyckel (Foreign Key)

En **främmande nyckel** pekar på en rad i en annan tabell. Den skapar relationen mellan tabellerna.

```sql
-- Standard SQL
CREATE TABLE Orders (
    id      INTEGER PRIMARY KEY,
    kund_id INTEGER REFERENCES Kund(id)
);
```

`kund_id` i `Orders` måste matcha ett `id` i `Kund` — databasen kontrollerar det automatiskt (om foreign key-stöd är aktiverat).

{: .note }
Glöm inte: SQLite aktiverar inte foreign keys som standard. Du måste köra `PRAGMA foreign_keys = ON;` i varje anslutning.

## NULL — frånvaron av ett värde

`NULL` är inte noll, inte en tom sträng, inte `false`. Det är **okänt**. En kund utan registrerat telefonnummer har `NULL` i telefonkolumnen — inte `""`.

Och här kommer en lurig sak. `NULL` påverkar hur du filtrerar:

```sql
-- Fel — returnerar alltid tomt
WHERE telefon = NULL

-- Rätt
WHERE telefon IS NULL
WHERE telefon IS NOT NULL
```

## Integritetsbegränsningar

Databasen kan kontrollera att data är korrekt — inte din applikation:

| Begränsning | Vad den gör |
|------------|------------|
| `NOT NULL` | Värdet måste finnas |
| `UNIQUE` | Värdet måste vara unikt i kolumnen |
| `PRIMARY KEY` | NOT NULL + UNIQUE |
| `FOREIGN KEY` | Refererar till en annan tabells PK |
| `CHECK` | Godkänd om ett villkor är sant |
| `DEFAULT` | Standardvärde om inget anges |

Mer om varje begränsning finns i [SQL → Begränsningar](../sql/begransningar/).
