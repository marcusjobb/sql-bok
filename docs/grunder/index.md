---
title: Grunder
description: "Vad är en relationsdatabas, hur är den uppbyggd, och varför fungerar SQL som det gör?"
nav_order: 10
has_children: true
---

# Grunder

Har du gjort en lista i ett kalkylblad? Bra, då kan du redan mer om databaser än du tror.

En relationsdatabas lagrar data i **tabeller** — rader och kolumner, precis som ett kalkylblad. Men till skillnad från ett kalkylblad kan en databas hantera miljontals rader, flera tabeller som refererar till varandra, och tusentals samtidiga användare — utan att tappa ett enda värde.

SQL (Structured Query Language) är det språk du använder för att prata med databasen. Det ser likadant ut oavsett om du kör MySQL, PostgreSQL, SQLite eller SQL Server — med små men viktiga skillnader som den här boken fokuserar på.

| Sida | Innehåll |
|------|---------|
| [Varför databaser?](varfor-databaser.md) | Vad en databas ger dig som en fil inte gör |
| [Relationsmodellen](relationsmodellen/) | Tabeller, rader, kolumner, primärnycklar och främmande nycklar |
| [Datatyper](datatyper/) | TEXT, INTEGER, DATE och vad varje databas kallar dem |
| [Databaser](databaser.md) | Skapa, byta namn på och ta bort databaser |
| [Tabeller](tabeller.md) | Skapa, fylla och ändra tabeller i fyra databaser |
| [Constraints](constraints.md) | Regler som stoppar skräpdata: PK, FK, NOT NULL, UNIQUE, CHECK, DEFAULT |
| [Databastyper](databastyper.md) | SQLite, MySQL, PostgreSQL och SQL Server jämförda |
| [Dataformat](dataformat.md) | JSON, XML, CSV och BSON |
| [Ordlista](ordlista.md) | Ordförklaringar |
| [Verktyg](verktyg/) | DB Browser, DBeaver, pgAdmin, SSMS — vilket verktyg till vilken databas |
| [Testa dig själv](testa-dig-sjalv/) | Kontrollera att du hänger med |
