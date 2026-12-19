---
title: "Rita databasen med dbdiagram.io"
description: "Skriv tabellerna som text i DBML och låt dbdiagram.io rita upp databasen, med kopplingstabeller och främmande nycklar."
author: Marcus Ackre Medina
parent: Databasdesign
nav_order: 52
---

# Rita databasen med dbdiagram.io

När tabellerna blir fler blir det svårt att hålla dem i huvudet. Vilken tabell pekar på vilken? Då hjälper det att *rita* databasen.

[dbdiagram.io](https://dbdiagram.io/) är ett gratis verktyg i webbläsaren. Du skriver tabellerna som text till vänster, och diagrammet ritas upp av sig självt till höger.

Vi ritar hjältedatabasen från [Tabeller](../grunder/tabeller.md).

## 1. Kom igång

Gå till [dbdiagram.io](https://dbdiagram.io/) och öppna appen. Vill du spara ditt diagram behöver du logga in.

![dbdiagram.io med exempeldiagrammet](images/dbdiagram-start.png)

Rensa bort exemplet som ligger i textrutan till vänster, så börjar vi från noll.

## 2. Den första tabellen

Språket heter **DBML** (Database Markup Language). En tabell ser ut så här:

```
Table Hero {
  id integer [pk, increment]
  name text
  alias text
}
```

Varje rad är en kolumn: först namnet, sedan datatypen. Inom hakparenteser `[...]` skriver vi regler:

| DBML | Betyder | SQL |
|---|---|---|
| `pk` | Primärnyckel | `PRIMARY KEY` |
| `increment` | Räknas upp automatiskt | `AUTOINCREMENT` |
| `not null` | Måste ha ett värde | `NOT NULL` |
| `unique` | Får inte förekomma två gånger | `UNIQUE` |

## 3. Städerna

```
Table City {
  id integer [pk, increment]
  name text [not null, unique]
}
```

![Hero och City i diagrammet](images/dbdiagram-hero-city.png)

## 4. Kopplingstabellen

`HeroCity` har två kolumner, och *tillsammans* är de primärnyckel. Så kan samma hjälte inte kopplas till samma stad två gånger:

```
Table HeroCity {
  heroId integer [not null]
  cityId integer [not null]

  indexes {
    (heroId, cityId) [pk]
  }
}
```

![Hero, City och HeroCity utan kopplingar](images/dbdiagram-three-tables.png)

## 5. Rita kopplingarna

Nu kommer det roliga. Med `Ref` drar vi streck mellan tabellerna:

```
Ref: HeroCity.heroId > Hero.id [delete: cascade]
Ref: HeroCity.cityId > City.id [delete: cascade]
```

![Hela diagrammet med kopplingarna](images/dbdiagram-connections.png)

`>` betyder *många-till-en*. Många rader i `HeroCity` kan peka på samma hjälte, och många kan peka på samma stad. `[delete: cascade]` är samma sak som `ON DELETE CASCADE` i SQL.

| Tecken | Betyder |
|---|---|
| `>` | många-till-en |
| `<` | en-till-många |
| `-` | en-till-en |
| `<>` | många-till-många |

> `<>` finns, men vi bygger hellre kopplingstabellen själva, som `HeroCity`. Då ser vi exakt hur databasen faktiskt lagrar kopplingen.

Lägg märke till att `Hero` och `City` inte har några streck till varandra. All koppling går via `HeroCity` i mitten.

## Hela koden

Kopiera in allt i dbdiagram så får du hela hjältedatabasen:

```
Table Hero {
  id integer [pk, increment]
  name text
  alias text
}

Table City {
  id integer [pk, increment]
  name text [not null, unique]
}

Table HeroCity {
  heroId integer [not null]
  cityId integer [not null]

  indexes {
    (heroId, cityId) [pk]
  }
}

Ref: HeroCity.heroId > Hero.id [delete: cascade]
Ref: HeroCity.cityId > City.id [delete: cascade]
```

## Bonus: exportera till SQL

Under **Export** kan dbdiagram skriva `CREATE TABLE`-satserna åt dig, för till exempel MySQL eller PostgreSQL. Men då måste man ha skapat ett konto på sidan. Jag rekommenderar att du hellre tar din DBML-kod och ber en AI omvandla den till vad du nu vill ha för språk, exempelvis SQLite eller varför inte en klass i ditt programmeringsspråk.

> ⚠️ **SQLite är lite speciellt.** Den exporterade koden lägger till främmande nycklar i efterhand med `ALTER TABLE ... ADD FOREIGN KEY`, och det stöder inte SQLite. För SQLite skriver vi dem direkt i `CREATE TABLE`, som vi gjorde i [Tabeller](../grunder/tabeller.md).

Till SQLite:

![En AI omvandlar DBML till SQLite](images/dbdiagram-ai-sqlite.png)


## Alternativ: Mermaid erDiagram

dbdiagram.io kräver webbläsaren. Mermaid är ett alternativ som renderas direkt på GitHub och i VS Code — du skriver diagrammet som ett kodblock i Markdown.

Samma hjältedatabas i Mermaid:

```mermaid
erDiagram
    Hero ||--o{ HeroCity : "bor i"
    City ||--o{ HeroCity : "hyser"

    Hero {
        int id PK
        string name
        string alias
    }
    City {
        int id PK
        string name
    }
    HeroCity {
        int heroId FK
        int cityId FK
    }
```

Fördelen: diagrammet versionshanteras i samma repo som koden. Nackdelen: du kan inte klicka och flytta runt tabellerna som i dbdiagram.io.

---

## TL;DR

- **dbdiagram.io** ritar databasen åt dig utifrån text.
- `Table` = tabell, `[pk]` = primärnyckel, `Ref:` = koppling.
- `>` många-till-en, `<` en-till-många, `-` en-till-en.
- Rita först, koda sedan. Det är mycket lättare att flytta ett streck än att bygga om en databas.
