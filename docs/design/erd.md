---
title: ERD-diagram
description: "Rita databasen med Mermaid erDiagram — entiteter, attribut, relationer och kardinalitet, steg för steg."
parent: Databasdesign
nav_order: 51
---

# ERD-diagram

Ett ER-diagram (Entity Relationship Diagram) är en ritning av databasen. Det visar vilka tabeller som finns, vad de innehåller, och hur de hänger ihop — innan en enda `CREATE TABLE` skrivs.

> Rita alltid diagrammet först. Fel i designen kostar ingenting att fixa på papper. Fel i en produktionsdatabas kostar mycket.

---

Har du någon gång ritat en tankekarta på en servett? Då har du redan börjat. Vi tar det en ruta och ett streck i taget.

## Entiteter och attribut

En **entitet** är en tabell. **Attribut** är kolumnerna. Vi markerar primärnyckeln med `PK` och främmande nycklar med `FK`.

```mermaid
erDiagram
    Kund {
        int Id PK
        string Namn
        string Epost
    }
    Orders {
        int Id PK
        int KundId FK
        date Datum
        decimal Summa
    }
    Produkt {
        int Id PK
        int KategoriId FK
        string Namn
        decimal Pris
    }
    OrderRad {
        int Id PK
        int OrderId FK
        int ProduktId FK
        int Antal
    }
    Kategori {
        int Id PK
        string Namn
    }
```

---

## Relationer och kardinalitet

Strecken mellan entiteterna visar hur de hänger ihop. Symbolerna i ändarna berättar hur många.

| Symbol | Läses som |
|--------|-----------|
| `\|\|` | exakt en |
| `o\|` | noll eller en |
| `o{` | noll eller fler |
| `\|{` | en eller fler |

```mermaid
erDiagram
    Kund ||--o{ Orders : "lägger"
    Orders ||--|{ OrderRad : "innehåller"
    Produkt ||--o{ OrderRad : "ingår i"
    Kategori ||--o{ Produkt : "kategoriserar"
```

`Kund ||--o{ Orders` — en kund kan ha noll eller fler beställningar. Varje beställning tillhör exakt en kund.

`Orders ||--|{ OrderRad` — en beställning måste ha minst en orderrad. En tom beställning är meningslös.

---

## Kopplingstabellen — N:M-relationer

`OrderRad` är en kopplingstabell. Den löser N:M-relationen mellan `Orders` och `Produkt`: en beställning kan innehålla många produkter, och en produkt kan finnas i många beställningar.

Vad händer utan `OrderRad`? Då skulle vi behöva lagra en lista av produkter direkt i `Orders`, och det bryter mot [1NF](../normalisering/1nf.md).

---

## Hela diagrammet

```mermaid
erDiagram
    Kund ||--o{ Orders : "lägger"
    Orders ||--|{ OrderRad : "innehåller"
    Produkt ||--o{ OrderRad : "ingår i"
    Kategori ||--o{ Produkt : "kategoriserar"

    Kund {
        int Id PK
        string Namn
        string Epost
    }
    Orders {
        int Id PK
        int KundId FK
        date Datum
        decimal Summa
    }
    Produkt {
        int Id PK
        int KategoriId FK
        string Namn
        decimal Pris
    }
    OrderRad {
        int Id PK
        int OrderId FK
        int ProduktId FK
        int Antal
    }
    Kategori {
        int Id PK
        string Namn
    }
```

---

## Verktyg

| Verktyg | Typ |
|---------|-----|
| Mermaid (inbyggt i GitHub/VS Code) | Kod — versionshanteringsbart |
| [dbdiagram.io](https://dbdiagram.io) | Online, DBML-syntax |
| draw.io | Online/offline, drag-and-drop |
| MySQL Workbench | EER-diagram, reverse engineering |

Mermaid är förstahandsvalet — diagrammet lever i samma repo som koden och följer med vid varje commit.

Glöm inte att uppdatera diagrammet när databasen ändras. En gammal karta är värre än ingen karta alls.
