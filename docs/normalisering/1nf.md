---
title: Första normalformen (1NF)
description: "Inga upprepade grupper, atomiska värden och en tydlig primärnyckel — grunden för alla normalformer."
parent: Normalisering
nav_order: 41
---

# Första normalformen (1NF)

En cell, en sak. Det är egentligen hela hemligheten, resten av sidan visar vad som händer när man fuskar.

En tabell är i 1NF om:

1. Varje kolumn innehåller **atomiska värden** — ett värde, inte en lista
2. Varje kolumn innehåller värden av **samma typ**
3. Varje rad är **unik** — det finns en primärnyckel
4. Kolumnordningen spelar ingen roll

---

## Problemet — en tabell som bryter mot 1NF

| order_id | kund | produkter |
|----------|------|-----------|
| 1 | Bella | Kaffe, Te, Choklad |
| 2 | Carlos | Te |
| 3 | Diana | Kaffe, Socker |

`produkter` är inte atomiskt — det innehåller en kommaseparerad lista. Det är en "upprepande grupp".

**Konsekvenser:**
- Hur hittar du alla orders som innehåller "Kaffe"? Du måste söka i strängen med `LIKE '%Kaffe%'`
- Hur räknar du antal produkter per order? Omöjligt utan att parsa strängen
- Vad händer om en produkt byter namn?

---

## Lösningen — separera i rader

```sql
CREATE TABLE OrderRad (
    order_id   INTEGER,
    kund       TEXT,
    produkt    TEXT,
    PRIMARY KEY (order_id, produkt)
);

INSERT INTO OrderRad VALUES
(1, 'Bella',  'Kaffe'),
(1, 'Bella',  'Te'),
(1, 'Bella',  'Choklad'),
(2, 'Carlos', 'Te'),
(3, 'Diana',  'Kaffe'),
(3, 'Diana',  'Socker');
```

Sådärja, nu är varje cell atomisk. Men… `kund` är fortfarande redundant (upprepas för varje orderrad). La du märke till det? Det löser vi i 2NF.

---

## Annat vanligt brott mot 1NF

Flera kolumner för samma koncept:

| order_id | produkt_1 | produkt_2 | produkt_3 |
|----------|-----------|-----------|-----------|
| 1 | Kaffe | Te | Choklad |
| 2 | Te | NULL | NULL |

`produkt_1`, `produkt_2`, `produkt_3` är en upprepande grupp — bara spretat ut i kolumner istället för rader. Vad händer när en order har fyra produkter? Ny kolumn?

Lösningen är densamma — en rad per produkt.

---

## Kontroll

Ställ dig dessa frågor om varje kolumn:

- Innehåller den en lista? → Brott mot 1NF
- Innehåller den flera saker separerade med komma, semikolon eller snedstreck? → Brott mot 1NF
- Har tabellen kolumner som `telefon_1`, `telefon_2`, `telefon_3`? → Brott mot 1NF
- Är varje rad unik? → Krävs för 1NF
