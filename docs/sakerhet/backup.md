---
title: Backup
description: "Hur du säkerhetskopierar SQLite, MySQL, PostgreSQL och SQL Server — och hur du återställer när katastrofen inträffar."
nav_order: 30
parent: Säkerhet
---

# Backup

En backup du aldrig behöver är bortkastad tid. En backup du saknar när du behöver den är en katastrof. Det är värt att göra det rätt.

Den goda nyheten: backup är tekniskt enkelt. Det som kräver disciplin är att faktiskt göra det regelbundet, spara kopiorna på rätt ställe, och testa återställning innan du behöver den på riktigt.

Och om det redan har gått illa? Andas. Det är just därför vi övar på det här *innan*.

## 3-2-1-regeln

Det finns en tumregel som alla databasproffs levt efter i decennier:

> **3** kopior av data · **2** olika lagringsmedia · **1** kopia offsite

Tre kopior: originalet plus två backups. Två media: till exempel lokal disk och molnet. En offsite: om kontoret brinner ska backupen överleva.

I praktiken för ett litet projekt: kör daglig backup till en mapp, synka mappen till cloud storage (Azure Blob, S3, Google Cloud Storage). Klart — det är 3-2-1.

## Typer av backup

| Typ | Vad kopieras | Fördel | Nackdel |
|-----|-------------|--------|---------|
| Full | Hela databasen | Enkel restore | Tar tid och plats |
| Differentiell | Allt sedan senaste full | Snabbare än full | Kräver senaste full för restore |
| Inkrementell | Allt sedan senaste backup | Minst data | Restore kräver full + alla inkrementella |
| Point-in-Time | Transaktionsloggar | Återställ till exakt sekund | Kräver full + loggar i sekvens |

För de flesta projekt: full backup dagligen är mer än tillräckligt.

## SQLite — kopiera filen

SQLite lagrar hela databasen i en enda fil. Det gör backup trivialt enkelt.

```bash
# Backup — kopiera filen
cp database.db backups/database_$(date +%Y%m%d_%H%M%S).db
```

Det är allt. Restore är att kopiera tillbaka.

```bash
# Restore
cp backups/database_20241025_143022.db database.db
```

### Om applikationen skriver till filen

En vanlig `cp` kan ge en inkonsekvent kopia om applikationen skriver just när du kopierar. SQLite har en inbyggd lösning:

```bash
# Säkert backup med sqlite3 — hanterar transaktioner korrekt
sqlite3 database.db ".backup 'backups/database_backup.db'"
```

### Exportera till SQL

```bash
# Exportera som textbaserat SQL-skript
sqlite3 database.db .dump > backup.sql

# Importera tillbaka
sqlite3 ny_database.db < backup.sql
```

SQL-formatet är läsbart och fungerar att flytta till annan databas om du migrerar.

## MySQL — mysqldump

`mysqldump` exporterar databasen till ett SQL-skript med `CREATE TABLE`- och `INSERT`-satser.

```bash
# Backup av en databas
mysqldump -u root -p heroesdb > backup.sql

# Backup med tidsstämpel
mysqldump -u root -p heroesdb > heroesdb_$(date +%Y%m%d_%H%M%S).sql

# Backup av alla databaser
mysqldump -u root -p --all-databases > all_databases.sql

# Komprimera direkt
mysqldump -u root -p heroesdb | gzip > backup.sql.gz
```

### Restore

```bash
# Restore till befintlig databas
mysql -u root -p heroesdb < backup.sql

# Restore från komprimerad fil
gunzip < backup.sql.gz | mysql -u root -p heroesdb
```

### Med Docker

```bash
# Backup
docker exec mysql-heroes mysqldump -uroot -pSuperSecret123 heroesdb \
  > heroesdb_$(date +%Y%m%d_%H%M%S).sql

# Restore
docker exec -i mysql-heroes mysql -uroot -pSuperSecret123 heroesdb \
  < backup.sql
```

### Automatisk backup (cron)

```bash
# crontab -e — kör varje dag kl 02:00
0 2 * * * mysqldump -uroot -pSuperSecret123 heroesdb \
  > /backups/heroesdb_$(date +\%Y\%m\%d).sql
```

## PostgreSQL — pg_dump

PostgreSQL använder `pg_dump` och `pg_dumpall`. Kommandona liknar mysqldump men har lite annan syntax.

```bash
# Backup i SQL-format
pg_dump -U postgres heroesdb > backup.sql

# Backup i anpassat format — snabbare restore, stöder parallellism
pg_dump -U postgres -Fc heroesdb > backup.dump

# Backup av alla databaser inklusive roller
pg_dumpall -U postgres > all_databases.sql
```

### Restore

```bash
# Restore från SQL-fil
psql -U postgres heroesdb < backup.sql

# Restore från anpassat format
pg_restore -U postgres -d heroesdb backup.dump

# Restore med parallellism (snabbare för stora databaser)
pg_restore -U postgres -d heroesdb -j 4 backup.dump
```

`-j 4` kör fyra parallella återställningsjobb.

### Undvika lösenordsprompten

```bash
# Sätt PGPASSWORD som miljövariabel
PGPASSWORD=mittlosenord pg_dump -U postgres heroesdb > backup.sql
```

### Automatisk backup (cron)

```bash
# crontab -e — kör varje dag kl 03:00
0 3 * * * PGPASSWORD=mittlosenord pg_dump -U postgres heroesdb \
  | gzip > /backups/heroesdb_$(date +\%Y\%m\%d).sql.gz
```

## SQL Server — BACKUP DATABASE

SQL Server har backup inbyggt i T-SQL. Du kör backup-kommandon som vanliga databasfrågor.

```sql
-- Full backup
BACKUP DATABASE HeroesDb
TO DISK = 'C:\Backups\HeroesDb_Full.bak'
WITH COMPRESSION, STATS = 10;
```

`WITH COMPRESSION` halverar ungefär filstorleken. `STATS = 10` skriver progress var tionde procent.

```sql
-- Differentiell backup (allt sedan senaste full)
BACKUP DATABASE HeroesDb
TO DISK = 'C:\Backups\HeroesDb_Diff.bak'
WITH DIFFERENTIAL, COMPRESSION;

-- Transaktionslogg (för Point-in-Time Recovery)
BACKUP LOG HeroesDb
TO DISK = 'C:\Backups\HeroesDb_Log.bak'
WITH COMPRESSION;
```

### Restore

```sql
-- Restore från full backup
RESTORE DATABASE HeroesDb
FROM DISK = 'C:\Backups\HeroesDb_Full.bak'
WITH REPLACE;

-- Restore full + differentiell + logg (i rätt ordning)
RESTORE DATABASE HeroesDb
FROM DISK = 'C:\Backups\HeroesDb_Full.bak'
WITH NORECOVERY;

RESTORE DATABASE HeroesDb
FROM DISK = 'C:\Backups\HeroesDb_Diff.bak'
WITH NORECOVERY;

RESTORE LOG HeroesDb
FROM DISK = 'C:\Backups\HeroesDb_Log.bak'
WITH RECOVERY;
```

`NORECOVERY` håller databasen offline för fler steg. `RECOVERY` på sista steget öppnar databasen.

SQL Server Agent i SSMS (SQL Server Management Studio) hanterar schemalagda jobb med GUI.

## Jämförelse

| | SQLite | MySQL | PostgreSQL | SQL Server |
|--|--------|-------|------------|------------|
| Backup | `cp` / `.backup` | `mysqldump` | `pg_dump` | `BACKUP DATABASE` |
| Restore | `cp` / `sqlite3` | `mysql` | `psql` / `pg_restore` | `RESTORE DATABASE` |
| Format | Fil / SQL | SQL | SQL / .dump | .bak |
| Komprimering | Via gzip | Via gzip | Via gzip / inbyggt | `WITH COMPRESSION` |
| Point-in-Time | Nej | Med binlog | Med WAL | Med transaktionslogg |
| Svårighetsgrad | Trivial | Enkel | Måttlig | Måttlig |

## Testa återställning

En backup du aldrig testat är ingen backup — den kan vara korrupt, eller återställningsproceduren kan ha ett fel du aldrig märkt.

Testa restore i en testmiljö minst en gång i månaden. Glöm inte det, framtida du kommer att tacka dig.

```bash
# SQLite — restore till annan fil och kontrollräkna
cp backups/heroesdb_backup.db /tmp/test_restore.db
sqlite3 /tmp/test_restore.db "SELECT COUNT(*) FROM Heroes;"

# MySQL — restore till testdatabas
mysql -u root -p -e "CREATE DATABASE test_restore;"
mysql -u root -p test_restore < backup.sql
mysql -u root -p -e "SELECT COUNT(*) FROM test_restore.Heroes;"

# PostgreSQL — restore till testdatabas
createdb -U postgres test_restore
pg_restore -U postgres -d test_restore backup.dump
psql -U postgres test_restore -c "SELECT COUNT(*) FROM heroes;"
```
