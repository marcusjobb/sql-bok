---
title: MySQL — installation och verktyg
description: "MySQL och MariaDB via Docker, native-installation och konfiguration av teckenkodning."
parent: MySQL / MariaDB
nav_order: 81
---

# Installation och verktyg

Vi börjar lätt med att få igång en databas. Går något snett kan du kasta containern och börja om, inget ont skett.

## Docker — rekommenderat för utveckling

```bash
# MySQL
docker run --name mysql \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=mydb \
  -p 3306:3306 \
  -d mysql:8.4

# MariaDB (API-kompatibel med MySQL)
docker run --name mariadb \
  -e MARIADB_ROOT_PASSWORD=root \
  -e MARIADB_DATABASE=mydb \
  -p 3306:3306 \
  -d mariadb:11
```

### docker-compose.yml

```yaml
services:
  mysql:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: mydb
      MYSQL_CHARACTER_SET_SERVER: utf8mb4
      MYSQL_COLLATION_SERVER: utf8mb4_unicode_ci
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```

Sätt alltid `utf8mb4` direkt i compose-filen — det är svårare att ändra i efterhand.

## Anslut med MySQL CLI inuti containern

```bash
docker exec -it mysql mysql -u root -proot mydb
```

## Lokal installation

**Ubuntu / Debian:**
```bash
sudo apt install mysql-server
sudo systemctl start mysql
sudo mysql_secure_installation   # konfigurera root-lösenord m.m.
```

**macOS:**
```bash
brew install mysql
brew services start mysql
```

**Windows:** ladda ner MySQL Installer från [dev.mysql.com](https://dev.mysql.com/downloads/installer/).

## Teckenkodning — alltid utf8mb4

MySQL:s `utf8` stödjer bara 3-byte-Unicode och missar emojis och vissa asiatiska tecken. Använd alltid `utf8mb4`.

```sql
-- Kontrollera nuvarande inställning
SHOW VARIABLES LIKE 'character_set%';
SHOW VARIABLES LIKE 'collation%';

-- Ändra per databas
ALTER DATABASE mydb
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

-- Ändra per tabell
ALTER TABLE Produkt
  CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

## Verktyg

| Verktyg | Typ | Plattform |
|---------|-----|-----------|
| MySQL Workbench | GUI | Mac, Windows, Linux |
| DBeaver | GUI (multi-databas) | Mac, Windows, Linux |
| phpMyAdmin | Webb | Alla |
| TablePlus | GUI | Mac, Windows |
| mysql (CLI) | Terminal | Alla |

### MySQL Workbench

```
https://dev.mysql.com/downloads/workbench/
```

Officiellt GUI-verktyg — diagram, query-editor, migrering.

## Anslutningssträng (.NET)

```
Server=localhost;Port=3306;Database=mydb;User=root;Password=root;CharSet=utf8mb4;
```

## MySQL vs MariaDB — välja rätt

| | MySQL | MariaDB |
|-|-------|---------|
| Ägare | Oracle | Community |
| Kompatibilitet | Referens | API-kompatibel med MySQL |
| JSON | Sedan 5.7 | Sedan 10.2 |
| Temporal tables | Nej | Ja |
| SEQUENCE | Nej | Ja |
| Licens | GPL / kommersiell | GPL |

För de flesta YH-projekt är MySQL och MariaDB utbytbara. MariaDB är förstahandsvalet i många Linux-distributioner.
