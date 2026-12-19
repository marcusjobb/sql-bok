# Backlog sql-bok

## Planerade sidor som aldrig skrevits

Raderna fanns som länkar i avsnittens indexsidor men sidorna saknades (länkkontrollen stoppade deployen). Raderna är borttagna; skriv sidan och lägg tillbaka raden.

| Avsnitt | Sida | Filnamn | Tänkt innehåll |
|---|---|---|---|
| grunder | Verktyg | `verktyg.md` | DB Browser, DBeaver, pgAdmin, SSMS — vilket verktyg till vilken databas |
| grunder | Testa dig själv | `testa-dig-sjalv.md` | Kontrollera att du hänger med |
| start | Scenarios | `scenarios.md` | Konkreta problem och hur du löser dem |
| mysql | Lagrade procedurer | `stored-procedures.md` | CREATE PROCEDURE, IN/OUT-parametrar |
| mysql | Triggers | `triggers.md` | BEFORE/AFTER INSERT/UPDATE/DELETE |
| mysql | Testa dig själv | `testa-dig-sjalv.md` | Övningar |
| postgresql | Window functions | `window-functions.md` | OVER, PARTITION BY, RANK, LAG, LEAD |
| postgresql | CTE | `cte.md` | WITH ... AS — common table expressions |
| postgresql | Extensions | `extensions.md` | pg_trgm, PostGIS, pgcrypto |
| postgresql | Testa dig själv | `testa-dig-sjalv.md` | Övningar |
| sakerhet | Användare och roller | `anvandare-roller.md` | CREATE USER, GRANT, REVOKE — minsta privilegiumsprincipen i praktiken |
| sakerhet | Testa dig själv | `testa-dig-sjalv.md` | Övningsfrågor |
| sql | Vyer | `vyer.md` | CREATE VIEW, uppdateringsbara vyer |
| sql | Index | `index-sidor.md` | CREATE INDEX, sammansatta index, när index hjälper |
| sql | Testa dig själv | `testa-dig-sjalv.md` | Övningsfrågor som täcker hela avsnittet |
| sqlite | Testa dig själv | `testa-dig-sjalv.md` | Övningar |
| sqlserver | Lagrade procedurer | `stored-procedures.md` | CREATE PROCEDURE, TRY/CATCH, OUTPUT-parametrar |
| sqlserver | Window functions | `window-functions.md` | ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD |
| sqlserver | Testa dig själv | `testa-dig-sjalv.md` | Övningar |

## Gjort

- [x] 2026-12-19: SQL-kommandon (tutorialspår), constraints, databaser, tabeller, databastyper, dataformat, ordlista, dbdiagram flyttade hit från kodböckerna.
- [x] 2026-12-19: Dependabot. astro 5 → 7 (`content.config.ts` med glob-loader), vite, sharp, undici m.fl. uppdaterade. 46 varningar → 4 moderate. Mergat i PR #4.
- [x] 2026-12-19: Temafärg. Cyan `#00a1b0` från portalen i stället för git-bokens röda (PR #5).

## Öppet

- **Dependabot, blockerat uppströms:** `css-what` (moderate) via `astro > svgo > css-select`. Ingen patch i astro 7-linjen, och `npm audit fix --force` nedgraderar astro. Kolla igen när svgo eller css-select släpper en fix.
