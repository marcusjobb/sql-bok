---
title: Säkerhet
description: "SQL injection, användare, roller och rättigheter — hur du skyddar databasen och begränsar vad som kan gå fel."
nav_order: 70
has_children: true
---

# Säkerhet

Vi börjar lugnt: ingen behöver bli säkerhetsexpert idag. Men låsa dörren ska vi kunna.

En databas utan säkerhetstänk är en tidsinställd bomb. Det räcker inte att koden fungerar — den måste vara motståndskraftig mot felaktig input, obehörig åtkomst och privilegieskalering.

| Sida | Innehåll |
|------|---------|
| [SQL Injection](sql-injection/) | Hur det fungerar, varför det är farligt, och hur parameteriserade frågor skyddar |
| [Användare och roller](anvandare-roller/) | CREATE USER, GRANT, REVOKE — minsta privilegiumsprincipen i praktiken |
| [Backup](backup/) | SQLite, MySQL, PostgreSQL och SQL Server — verktyg, kommandon och 3-2-1-regeln |
| [Testa dig själv](testa-dig-sjalv/) | Övningsfrågor |
