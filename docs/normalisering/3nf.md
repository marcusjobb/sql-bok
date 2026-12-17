---
title: Tredje normalformen (3NF)
description: "Inga transitiva beroenden — varje icke-nyckelkolumn beror direkt på primärnyckeln, inte via en annan icke-nyckelkolumn."
parent: Normalisering
nav_order: 43
---

# Tredje normalformen (3NF)

En tabell är i 3NF om den:

1. Är i **2NF**
2. Inga icke-nyckelkolumner beror **transitivt** på primärnyckeln via en annan icke-nyckelkolumn

Enkelt sagt: varje kolumn ska berätta något om nyckeln — inte om en annan kolumn.

---

Namnet låter värre än det är. Vi tittar på en tabell så ser du det direkt.

## Problemet — transitivt beroende

| anställd_id | namn | avdelning_kod | avdelning_namn |
|-------------|------|--------------|----------------|
| 1 | Bella | MARK | Marknadsföring |
| 2 | Carlos | IT | IT-avdelningen |
| 3 | Diana | MARK | Marknadsföring |

Primärnyckel: `anställd_id`.

`avdelning_kod` beror på `anställd_id` ✅  
`avdelning_namn` beror på `avdelning_kod` — inte direkt på `anställd_id` ❌

Det är ett **transitivt beroende**: `anställd_id → avdelning_kod → avdelning_namn`.

**Konsekvenser:**
- Om "Marknadsföring" döps om till "Brand & Marketing" måste du uppdatera alla rader för MARK-anställda
- Missar du en rad → inkonsistent data

---

## Lösningen — extrahera avdelningsdata

```sql
CREATE TABLE Avdelning (
    kod  CHAR(4) PRIMARY KEY,
    namn TEXT    NOT NULL
);

CREATE TABLE Anställd (
    id           INTEGER PRIMARY KEY,
    namn         TEXT    NOT NULL,
    avdelning_kod CHAR(4) REFERENCES Avdelning(kod)
);

INSERT INTO Avdelning VALUES ('MARK', 'Marknadsföring'), ('IT', 'IT-avdelningen');
INSERT INTO Anställd VALUES (1, 'Bella', 'MARK'), (2, 'Carlos', 'IT'), (3, 'Diana', 'MARK');
```

Nu finns "Marknadsföring" på ett enda ställe. Ändrar du namnet ändrar du en rad i `Avdelning` — resten uppdateras via join.

---

## Minnesregel

> "The key, the whole key, and nothing but the key — so help me Codd."

- **1NF**: varje kolumn beror på **nyckeln** (inte upprepade grupper)
- **2NF**: varje kolumn beror på **hela nyckeln** (inte partiellt)
- **3NF**: varje kolumn beror på **ingenting utom nyckeln** (inte transitivt)

---

Ja, "so help me Codd" är ett skämt för databasnördar. Nu är du en av dem.

## Räcker 3NF?

För de flesta applikationer: ja. 3NF eliminerar de vanligaste anomalierna.

Det finns högre former:

| Form | Kräver |
|------|--------|
| BCNF (Boyce-Codd) | Varje determinator är en kandidatnyckel |
| 4NF | Inga multivärde-beroenden |
| 5NF | Inga join-beroenden |

I praktiken arbetar man med 3NF och denormaliserar medvetet när det behövs för prestanda.
