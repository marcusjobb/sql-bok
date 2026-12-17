---
title: Denormalisering
description: "Medveten avvikelse från normalisering för bättre prestanda — när det är rätt val och när det är en dålig ursäkt."
parent: Normalisering
nav_order: 44
---

# Denormalisering

Först lär man sig reglerna, sedan när man får bryta mot dem. Lite som att lägga godisskålen på köksbordet: det går snabbare att komma åt, men någon måste hålla koll.

Denormalisering är att **medvetet** bryta mot normalformerna — vanligtvis för att förbättra läsprestanda. Det är ett arkitekturbeslut, inte ett misstag.

{: .warning }
Denormalisering löser ett prestanda-problem genom att skapa ett underhållsproblem. Gör det bara när du har mätt att du faktiskt har ett problem.

---

## När normalisering skapar problem

En fullt normaliserad databas kräver joins för nästan alla queries. Joins är inte gratis — för stora tabeller med komplexa joins kan det bli en flaskhals.

```sql
-- Hämta ett orderkort — normaliserad databas
SELECT o.id, k.namn, k.epost, a.gata, a.stad,
       p.namn AS produkt, rad.antal, p.pris
FROM   Orders o
JOIN   Kund k   ON k.id = o.kund_id
JOIN   Adress a ON a.id = k.adress_id
JOIN   OrderRad rad ON rad.order_id = o.id
JOIN   Produkt p ON p.id = rad.produkt_id
WHERE  o.id = 42;
```

Fem tabeller, fyra joins. Fungerar utmärkt för tusen ordrar. Kan bli ett problem för miljonerna.

---

## Vanliga denormaliseringsmönster

### 1. Cachelagra beräknade värden

```sql
-- Normaliserat: beräkna ordertotal i varje query
SELECT SUM(rad.antal * p.pris)
FROM   OrderRad rad
JOIN   Produkt p ON p.id = rad.produkt_id
WHERE  rad.order_id = 42;

-- Denormaliserat: lagra totalen i Orders-tabellen
ALTER TABLE Orders ADD COLUMN total DECIMAL(10,2);

-- Uppdatera vid varje ändring (trigger eller applikationskod)
UPDATE Orders SET total = (
    SELECT SUM(rad.antal * p.pris)
    FROM   OrderRad rad
    JOIN   Produkt p ON p.id = rad.produkt_id
    WHERE  rad.order_id = Orders.id
) WHERE id = 42;
```

Trade-off: läsningen är O(1) istället för O(n joins), men du måste hålla `total` synkroniserad vid varje ändring.

### 2. Duplicera data för snabbare läsning

```sql
-- Lägg till kund_namn direkt i Orders (duplicerat från Kund)
ALTER TABLE Orders ADD COLUMN kund_namn TEXT;
```

Nu kan du hämta orders utan att joina Kund. Men om kundens namn ändras måste du uppdatera båda tabellerna.

### 3. Kollapsa tabeller (wide tables)

Slå ihop Kund och Adress om du alltid hämtar dem tillsammans:

```sql
-- Istället för Kund + Adress som separata tabeller
CREATE TABLE Kund (
    id     INTEGER PRIMARY KEY,
    namn   TEXT,
    epost  TEXT,
    gata   TEXT,
    stad   TEXT,
    postnr TEXT
);
```

Förlorar flexibilitet (en kund kan inte ha flera adresser utan att byta design), men queries blir enklare.

---

## Underhållsproblemet

Varje denormalisering skapar en synkroniseringsuppgift:

| Denormalisering | Vad som kan gå fel |
|----------------|-------------------|
| Cachat beräknat värde | Totalen stämmer inte om en rad uppdateras utan att cachen uppdateras |
| Duplicerat namn | Namnen divergerar om uppdateringen missar en tabell |
| Kollapsad tabell | Svårt att stödja en kund med flera adresser senare |

Triggers kan automatisera synkronisering — men triggers är osynliga och svåra att debugga.

---

## Checklista — är denormalisering rätt?

1. Har du **mätt** ett faktiskt prestandaproblem? (Inte antat.)
2. Har du provat **index** först? (Index löser ofta problemet utan denormalisering.)
3. Kan du acceptera risken för **inkonsistens** om en uppdatering missar?
4. Har du en plan för att hålla duplicerad data **synkroniserad**?

Om svaret på 1 är nej: normalisera. Om svaret på 4 är nej: normalisera. Ser du mönstret? :-)
