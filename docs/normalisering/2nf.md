---
title: Andra normalformen (2NF)
description: "Alla icke-nyckelkolumner beror på hela primärnyckeln — inte bara en del av den."
parent: Normalisering
nav_order: 42
---

# Andra normalformen (2NF)

En tabell är i 2NF om den:

1. Är i **1NF**
2. Alla icke-nyckelkolumner beror på **hela** primärnyckeln — inte bara en del av den

2NF är bara relevant när primärnyckeln är **sammansatt** (består av flera kolumner). Om primärnyckeln är en enda kolumn är 2NF automatiskt uppfyllt.

---

## Problemet — partiellt beroende

Fortsätter från 1NF-exemplet:

| order_id | produkt | kund | kund_stad |
|----------|---------|------|-----------|
| 1 | Kaffe | Bella | Göteborg |
| 1 | Te | Bella | Göteborg |
| 1 | Choklad | Bella | Göteborg |
| 2 | Te | Carlos | Stockholm |
| 3 | Kaffe | Diana | Malmö |

Primärnyckeln är `(order_id, produkt)`.

**Problemet:** Ser du att Bella bor i Göteborg tre gånger om? `kund` och `kund_stad` beror bara på `order_id`, inte på `produkt`. Det är ett **partiellt beroende**.

**Konsekvenser:**
- Om Bella flyttar till Malmö måste du uppdatera tre rader — och om du missar en har du inkonsistent data
- En uppdateringsanomalier är garanterad förr eller senare

---

## Lösningen — dela upp tabellen

```sql
-- Orders-tabell (kunden hör till ordern, inte orderraden)
CREATE TABLE Orders (
    id      INTEGER PRIMARY KEY,
    kund_id INTEGER REFERENCES Kund(id)
);

-- Produkt hör till orderraden
CREATE TABLE OrderRad (
    order_id   INTEGER REFERENCES Orders(id),
    produkt    TEXT,
    PRIMARY KEY (order_id, produkt)
);

-- Kunden är sin egen tabell
CREATE TABLE Kund (
    id   INTEGER PRIMARY KEY,
    namn TEXT NOT NULL,
    stad TEXT
);
```

Nu beror varje kolumn på hela sin primärnyckel:
- I `Kund`: `namn` och `stad` beror på `id` ✅
- I `Orders`: `kund_id` beror på `id` ✅
- I `OrderRad`: ingenting annat — hela primärnyckeln definierar raden ✅

---

## Visuellt

```mermaid
erDiagram
    Kund {
        int id PK
        string namn
        string stad
    }
    Orders {
        int id PK
        int kund_id FK
    }
    OrderRad {
        int order_id PK, FK
        string produkt PK
    }
    Kund ||--o{ Orders : "lägger"
    Orders ||--|{ OrderRad : "innehåller"
```

---

## Kontroll

Ställ dig dessa frågor:

- Har tabellen en sammansatt primärnyckel?
  - Ja → Finns det kolumner som bara beror på en del av nyckeln? → Brott mot 2NF
  - Nej → 2NF är automatiskt uppfyllt (men 3NF kan fortfarande brytas)
- Upprepar du information som tillhör "halva" primärnyckeln i varje rad? → Brott mot 2NF
