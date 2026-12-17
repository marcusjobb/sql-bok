---
title: Normalisering
description: "1NF, 2NF, 3NF och denormalisering — hur du designar en databas som är korrekt, konsistent och underhållbar."
nav_order: 40
has_children: true
---

# Normalisering

Har du någon gång ändrat ett telefonnummer i en Excel-fil och sedan hittat det gamla på tre andra ställen? Då vet du redan varför det här kapitlet finns.

Normalisering är processen att strukturera en databas för att minimera redundans och förhindra anomalier. En onormaliserad databas är som en enorm Excel-tabell — svår att uppdatera utan att introducera inkonsistenser.

## Vad är en anomali?

| Typ | Vad händer |
|-----|-----------|
| **Uppdateringsanomalier** | Samma information finns på flera ställen — du uppdaterar ett ställe men glömmer ett annat |
| **Insättningsanomalier** | Du kan inte lagra information utan att lägga till annan information |
| **Raderingsanomalier** | Att ta bort en rad förstör annan information du ville behålla |

## Normalformer

| Form | Vad den kräver |
|------|---------------|
| [1NF](1nf/) | Inga upprepade grupper, atomiska värden, primärnyckel |
| [2NF](2nf/) | 1NF + alla icke-nyckelkolumner beror på hela primärnyckeln |
| [3NF](3nf/) | 2NF + inga transitiva beroenden |
| [Denormalisering](denormalisering/) | Medveten avvikelse för prestanda |

De flesta produktionsdatabaser siktar på 3NF. Det finns högre normalformer (BCNF, 4NF, 5NF) — de är sällan nödvändiga i vanlig applikationsutveckling.

## Normaliseringsprocessen

```mermaid
flowchart TD
    A["Onormaliserad tabell\n(platt struktur)"]
    A -->|"Atomiska värden\nEn sak per kolumn"| B["1NF"]
    B -->|"Ta bort partiella\nberoenden"| C["2NF"]
    C -->|"Ta bort transitiva\nberoenden"| D["3NF"]
    D -->|"Medveten avvikelse\npå verklig data"| E["Denormalisering"]
```
